---
title: "ThreadLocal과 요청 컨텍스트"
excerpt: "스레드마다 따로 값을 들고 다니는 ThreadLocal, 그리고 꼭 지워야 하는 이유"

categories:
  - Architecture
tags:
  - [Architecture, Java, ThreadLocal]

permalink: /architecture/threadlocal/

toc: true
toc_sticky: true

date: 2026-12-31
last_modified_at: 2026-12-31
---

## ThreadLocal
[멀티테넌트 글](/architecture/multi-tenancy/)에서 "현재 테넌트를 `ThreadLocal`에 저장해 두고, 요청이 끝나면 꼭 지운다"고 짧게 쓰고 넘어갔는데요.
이번에는 그 `ThreadLocal`이 무엇이고, 왜 꼭 지워야 하는지 알아보겠습니다.

`ThreadLocal`은 스레드마다 따로 값을 가지는 변수입니다.
변수는 하나인데, 스레드 1이 넣은 값은 스레드 1만 보고 스레드 2가 넣은 값은 스레드 2만 봅니다.

사물함으로 생각하면 쉽습니다.
일반 static 변수는 사무실 가운데 놓인 화이트보드 하나라서, 누가 쓰면 다른 사람이 쓴 내용이 지워집니다.
`ThreadLocal`은 사람마다 하나씩 있는 개인 사물함이라서, 같은 "사물함"이라고 불러도 각자 자기 것만 열어봅니다.

쓰는 방법은 간단합니다.

```java
ThreadLocal<String> tenant = new ThreadLocal<>();

tenant.set("cafe_a");   // 지금 스레드에 값 넣기
tenant.get();           // 지금 스레드의 값 꺼내기
tenant.remove();        // 지금 스레드의 값 지우기
```


### 왜 필요할까요
웹 서버는 요청 하나를 스레드 하나가 처리합니다. 카페 A 요청과 카페 B 요청이 동시에 들어오면 서로 다른 스레드가 하나씩 맡습니다.

요청을 처리하다 보면 "지금 어느 카페 요청인지"를 여러 곳에서 알아야 합니다.
Controller, Service, Repository까지 메서드마다 `tenantId`를 파라미터로 넘길 수도 있지만, 금방 귀찮아지고 하나쯤은 빠뜨리게 됩니다.

그렇다고 static 변수 하나에 넣어두면 어떻게 될까요? 직접 비교해 보겠습니다.

```java
public class StaticVsThreadLocal {

    // 모든 스레드가 같이 쓰는 변수
    static String staticTenant;
    // 스레드마다 따로 가지는 변수
    static final ThreadLocal<String> localTenant = new ThreadLocal<>();

    static void handle(String tenant) {
        staticTenant = tenant;
        localTenant.set(tenant);

        sleep(100); // 처리하는 데 시간이 걸린다고 가정

        System.out.println(Thread.currentThread().getName()
                + " / 요청: " + tenant
                + " / static: " + staticTenant
                + " / ThreadLocal: " + localTenant.get());
        localTenant.remove();
    }

    public static void main(String[] args) throws InterruptedException {
        Thread a = new Thread(() -> handle("cafe_a"), "스레드-1");
        Thread b = new Thread(() -> handle("cafe_b"), "스레드-2");
        a.start();
        sleep(10);
        b.start();
        a.join();
        b.join();
    }

    static void sleep(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
    }
}
```

```
스레드-1 / 요청: cafe_a / static: cafe_b / ThreadLocal: cafe_a
스레드-2 / 요청: cafe_b / static: cafe_b / ThreadLocal: cafe_b
```

스레드 1은 카페 A 요청을 처리하는 중이었는데, 그사이 스레드 2가 static 변수를 `cafe_b`로 덮어썼습니다.
그래서 스레드 1이 static 변수를 읽으면 `cafe_b`가 나옵니다. A 카페 화면에 B 카페 데이터가 나가는 상황입니다.

`ThreadLocal`은 각자 자기 값을 그대로 가지고 있습니다.
요청 하나가 끝날 때까지 들고 다녀야 하는 값, 그러니까 "지금 요청의 정보"를 넣어두기에 딱 맞습니다.
이런 정보를 요청 컨텍스트(Request Context)라고 부릅니다.


### 왜 꼭 지워야 할까요
여기가 제일 중요합니다.

웹 서버는 요청이 올 때마다 스레드를 새로 만들지 않습니다. 미리 만들어 둔 스레드를 돌려 씁니다(스레드 풀).
요청이 끝나도 스레드는 사라지지 않고 다음 요청을 받으러 가는데, 이때 `ThreadLocal`에 넣어둔 값도 같이 남아 있습니다.

스레드가 1개뿐인 풀로 재현해 보겠습니다.

```java
import java.util.concurrent.*;

public class PoolLeak {

    static final ThreadLocal<String> TENANT = new ThreadLocal<>();

    // 지우지 않는 요청 처리
    static void handleWithoutClear(String tenant) {
        if (tenant != null) TENANT.set(tenant);
        System.out.println("요청(" + tenant + ") -> 현재 테넌트: " + TENANT.get());
    }

    // finally 에서 지우는 요청 처리
    static void handleWithClear(String tenant) {
        if (tenant != null) TENANT.set(tenant);
        try {
            System.out.println("요청(" + tenant + ") -> 현재 테넌트: " + TENANT.get());
        } finally {
            TENANT.remove();
        }
    }

    public static void main(String[] args) throws Exception {
        // 스레드 1개를 돌려 쓰는 풀
        ExecutorService pool = Executors.newFixedThreadPool(1);

        System.out.println("== remove 안 할 때 ==");
        pool.submit(() -> handleWithoutClear("cafe_a")).get();
        // 테넌트 정보가 없는 요청
        pool.submit(() -> handleWithoutClear(null)).get();

        // 다음 실험을 위해 정리
        pool.submit(TENANT::remove).get();

        System.out.println("== finally 에서 remove 할 때 ==");
        pool.submit(() -> handleWithClear("cafe_a")).get();
        pool.submit(() -> handleWithClear(null)).get();

        pool.shutdown();
    }
}
```

```
== remove 안 할 때 ==
요청(cafe_a) -> 현재 테넌트: cafe_a
요청(null) -> 현재 테넌트: cafe_a
== finally 에서 remove 할 때 ==
요청(cafe_a) -> 현재 테넌트: cafe_a
요청(null) -> 현재 테넌트: null
```

두 번째 요청은 테넌트 정보 없이 들어왔는데, 지우지 않았을 때는 이전 요청의 `cafe_a`가 그대로 나옵니다.
실제 서버라면 다른 사람의 요청이 카페 A 권한으로 처리되는 것입니다. 에러도 안 나서 알아채기도 어렵습니다.

`finally`에서 `remove()`를 하면 요청이 성공하든 예외가 나든 항상 지워지니까 다음 요청은 깨끗한 상태로 시작합니다.
그래서 `ThreadLocal`은 **넣는 곳과 지우는 곳을 항상 한 쌍으로** 만들어야 합니다.

덤으로, 안 지우면 값이 스레드에 계속 붙어 있어서 메모리도 낭비됩니다. 큰 객체를 넣어둔 경우에는 메모리 누수의 원인이 되기도 합니다.


### 다른 스레드로 넘어가면 어떻게 될까요
`ThreadLocal`은 이름 그대로 그 스레드에만 있는 값입니다. 그래서 작업을 다른 스레드에 넘기면 값이 따라가지 않습니다.
Spring의 `@Async`, 스케줄러, `CompletableFuture`, 직접 만든 스레드 모두 마찬가지입니다.

```java
import java.util.concurrent.*;

public class AsyncLoss {

    static final ThreadLocal<String> TENANT = new ThreadLocal<>();

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(1);
        TENANT.set("cafe_a");
        System.out.println("요청 스레드: " + TENANT.get());

        // 1) 그냥 다른 스레드로 넘기면 값이 없다
        pool.submit(() -> {
            System.out.println("작업 스레드: " + TENANT.get());
        }).get();

        // 2) 넘기기 전에 값을 꺼내서 같이 넘겨준다
        String tenant = TENANT.get();
        pool.submit(() -> {
            TENANT.set(tenant);
            try {
                System.out.println("작업 스레드: " + TENANT.get());
            } finally {
                TENANT.remove();
            }
        }).get();

        TENANT.remove();
        pool.shutdown();
    }
}
```

```
요청 스레드: cafe_a
작업 스레드: null
작업 스레드: cafe_a
```

그냥 넘기면 작업 스레드에서는 `null`이 나오고, 값을 같이 넘겨준 두 번째는 `cafe_a`가 나옵니다.
해결 방법은 넘기기 전에 값을 꺼내서 같이 넘겨주고, 작업 스레드에서 다시 넣은 다음 끝나면 지우는 것입니다.
작업 스레드도 풀에서 돌려 쓰는 스레드이기 때문에 여기서도 `finally`에서 지워야 합니다.

`InheritableThreadLocal`이라는 것도 있는데요. 부모 스레드의 값을 자식 스레드가 만들어질 때 복사해 줍니다.
그런데 스레드 풀은 스레드를 미리 만들어 두고 돌려 쓰기 때문에, 처음 만들어질 때 복사된 값이 계속 남습니다.
풀과 같이 쓰면 오히려 엉뚱한 값이 나올 수 있어서, 위처럼 직접 넘겨주는 쪽이 안전합니다.


### Spring에서는 어떻게 쓸까요
요청마다 넣고 지우는 코드를 Controller마다 쓸 수는 없으니, 보통 Filter에서 한 번에 처리합니다.
모든 요청은 Filter를 거쳐서 들어오고 나가니까, 넣고 지우는 걸 한 곳에서 짝지어 둘 수 있습니다.

```java
// 개념 코드: 요청 시작에 넣고, 끝나면 무조건 지운다
public class TenantFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain)
            throws ServletException, IOException {
        // 혹시 남아 있을지 모르는 값부터 정리
        TenantContext.clear();
        try {
            // 토큰, 헤더 등에서 테넌트를 알아낸다
            String tenantId = resolveTenant(request);
            TenantContext.set(tenantId);
            chain.doFilter(request, response);   // 실제 요청 처리
        } finally {
            TenantContext.clear();
        }
    }
}
```

시작할 때도 한 번 지우는 건, 어디선가 정리를 빠뜨렸더라도 이 요청만큼은 깨끗하게 시작하려는 것입니다.

`@Async`처럼 다른 스레드로 넘어가는 경우에는 Spring의 `TaskDecorator`를 쓰면 위에서 손으로 했던 "꺼내서 넘기고, 다시 넣고, 지우기"를 한 곳에 모아둘 수 있습니다.

```java
// 개념 코드: @Async 로 넘어갈 때 테넌트를 같이 넘겨준다
public class TenantTaskDecorator implements TaskDecorator {

    @Override
    public Runnable decorate(Runnable task) {
        String tenantId = TenantContext.get();   // 요청 스레드에서 꺼내고
        return () -> {
            TenantContext.set(tenantId);         // 작업 스레드에서 넣고
            try {
                task.run();
            } finally {
                TenantContext.clear();           // 끝나면 지운다
            }
        };
    }
}
```


### 이미 쓰고 있던 곳
사실 Spring을 쓰고 있다면 이미 `ThreadLocal`을 많이 쓰고 있습니다.

* `SecurityContextHolder`: 로그인한 사용자 정보를 기본적으로 `ThreadLocal`에 넣어둡니다. 어디서든 `SecurityContextHolder.getContext()`로 꺼낼 수 있는 이유입니다.
* `@Transactional`: 트랜잭션에서 쓰는 DB 커넥션을 `ThreadLocal`에 묶어둡니다. 그래서 같은 스레드 안의 Repository들이 같은 커넥션, 같은 트랜잭션을 씁니다.
* `RequestContextHolder`: 지금 처리 중인 `HttpServletRequest`를 어디서든 꺼낼 수 있게 해줍니다.

그래서 `@Async`로 넘긴 메서드에서 로그인 사용자가 안 보이거나, 트랜잭션이 따로 도는 것도 같은 이유입니다. 스레드가 바뀌었기 때문입니다.


## 정리
* `ThreadLocal`은 스레드마다 따로 값을 가지는 변수라서, 요청 하나 동안 들고 다닐 정보(요청 컨텍스트)를 넣어두기 좋습니다.
* 서버는 스레드를 돌려 쓰기 때문에 `finally`에서 꼭 `remove()`해야 합니다. 안 지우면 다음 요청이 이전 요청의 값을 그대로 받습니다.
* 다른 스레드로 일을 넘기면 값이 따라가지 않으니 직접 넘겨줘야 합니다. Spring에서는 `TaskDecorator`로 한 곳에 모을 수 있습니다.
* Spring에서는 Filter에서 넣고 지우는 걸 한 쌍으로 만들어 두는 게 보통입니다.


## 참고
* [Java ThreadLocal 문서](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ThreadLocal.html)
* [Spring Framework - TaskDecorator](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/task/TaskDecorator.html)
* [Spring Security - SecurityContextHolder](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html#servlet-authentication-securitycontextholder)
