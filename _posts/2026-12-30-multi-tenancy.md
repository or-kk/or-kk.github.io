---
title: "멀티테넌트(Multi-tenancy) 개념 정리"
excerpt: "하나의 서비스로 여러 고객을 동시에 서비스하는 구조"

categories:
  - Architecture
tags:
  - [Architecture, Multi-tenancy]

permalink: /architecture/multi-tenancy/

toc: true
toc_sticky: true

date: 2026-12-30
last_modified_at: 2026-12-30
---

## 멀티테넌트
멀티테넌트(Multi-tenancy)는 서버 하나, 코드 하나로 여러 고객을 같이 서비스하는 구조입니다.
대신 고객끼리 서로의 데이터는 볼 수 없게 나눠 둡니다.

여기서 고객 한 곳을 **테넌트(Tenant)** 라고 부릅니다.
회사, 매장, 학교, 병원처럼 "자기 데이터를 따로 가져야 하는 단위"라고 보면 됩니다.

반대는 싱글테넌트인데요. 고객이 생길 때마다 서버와 DB를 하나씩 따로 띄워주는 방식입니다.

아파트로 생각하면 쉽습니다.
싱글테넌트는 단독주택을 고객 수만큼 짓는 것이고, 멀티테넌트는 아파트 한 동에 여러 집이 사는 것입니다.
아파트는 건물, 엘리베이터, 관리실을 같이 쓰지만 각 집 안은 따로입니다.
서비스로 바꿔 말하면 서버, 코드, 인프라는 같이 쓰고 데이터와 설정은 따로 갖는 것입니다.


### 왜 필요할까요
카페 주문 서비스를 만든다고 해보겠습니다. 카페 A, B, C가 하나씩 가입합니다.

싱글테넌트로 만들면 카페가 100개일 때 서버 100대, DB 100개를 운영해야 합니다.
버그 하나를 고쳐도 100번 배포해야 하고, 손님이 적은 카페의 서버는 거의 놀고 있게 됩니다.

멀티테넌트로 만들면 서버 한 벌로 모든 카페를 처리합니다.
한 번 배포하면 모든 카페에 같이 반영되고, 자원도 나눠 쓰니까 낭비가 적습니다.
그래서 Slack, Notion, Shopify 같은 SaaS 대부분이 이 구조입니다.

대신 지켜야 할 게 하나 있습니다. **A 카페가 B 카페의 주문을 보면 안 됩니다.**
이걸 격리(Isolation)라고 하는데, 멀티테넌트에서 제일 중요한 부분입니다.


### 데이터는 어떻게 나눌까요
크게 3가지 방법이 있습니다.

#### ① 테넌트마다 DB를 따로 두기
```
cafe_a_db    cafe_b_db    cafe_c_db
```
카페마다 DB 자체가 다릅니다. 섞일 일이 없으니 제일 안전하고, 카페 하나만 백업하거나 지우기도 쉽습니다.
대신 카페가 늘어날수록 관리할 DB가 늘어나서 비용이 많이 듭니다.
금융이나 의료처럼 데이터를 확실히 나눠야 하는 곳, 또는 아주 큰 고객에게 많이 씁니다.

#### ② 같은 DB 안에서 스키마만 따로 두기
```
shop_db
 ├─ cafe_a.orders
 ├─ cafe_b.orders
 └─ cafe_c.orders
```
DB는 하나인데 그 안에 카페별로 방(스키마)을 나눈 것입니다. ①과 ③의 중간 정도입니다.
불편한 점은 테이블 구조를 바꿀 때 모든 스키마에 똑같이 적용해야 한다는 것입니다.
테넌트가 수십~수백 개 정도로 관리할 만할 때 많이 씁니다.

#### ③ 테이블은 같이 쓰고 `tenant_id`로 구분하기
모든 카페의 주문을 한 테이블에 넣고, 어느 카페 주문인지 적는 컬럼을 하나 둡니다.

```sql
CREATE TABLE orders (
  id        INTEGER PRIMARY KEY,
  tenant_id TEXT    NOT NULL,   -- 어느 카페의 주문인지
  item      TEXT    NOT NULL,
  price     INTEGER NOT NULL
);
CREATE INDEX idx_orders_tenant ON orders (tenant_id);
```

데이터는 이렇게 들어갑니다.

| id | tenant_id | item | price |
|---|---|---|---|
| 1 | cafe_a | 아메리카노 | 4500 |
| 2 | cafe_a | 라떼 | 5000 |
| 3 | cafe_b | 아메리카노 | 4000 |

조회할 때는 항상 `tenant_id` 조건을 붙여야 합니다.

```sql
-- 카페 A의 주문만
SELECT item, price FROM orders WHERE tenant_id = 'cafe_a';
-- 아메리카노 4500 / 라떼 5000

-- WHERE 를 빠뜨리면 다른 카페 주문까지 전부 나온다
SELECT item, price FROM orders;
-- 아메리카노 4500 / 라떼 5000 / 아메리카노 4000
```

비용이 제일 적고 카페가 새로 생겨도 행만 추가하면 되니 편합니다.
그런데 쿼리에서 `tenant_id` 조건 하나만 빠뜨려도 다른 카페 데이터가 그대로 보입니다. 세 방법 중에 사고가 제일 나기 쉽습니다.
작은 테넌트가 아주 많은 서비스에서 주로 씁니다.

정리하면 ①에서 ③으로 갈수록 비용은 싸지고, 대신 격리는 코드로 신경 써야 하는 부분이 많아집니다.
실무에서는 섞어 쓰기도 합니다. 일반 고객은 ③으로, 큰 고객만 ①로 빼는 식입니다.


### 어느 테넌트의 요청인지 어떻게 알까요
요청이 들어오면 서버는 먼저 "이건 어느 카페 요청이지?"부터 정해야 합니다. 보통 이런 곳에서 알아냅니다.

* 서브도메인: `cafe-a.myshop.com`
* URL 경로: `/cafe-a/orders`
* HTTP 헤더: `X-Tenant-Id: cafe_a`
* 로그인 토큰(JWT) 안에 넣어둔 `tenant_id`

주의할 점은 헤더나 URL은 사용자가 마음대로 바꿀 수 있다는 것입니다.
그래서 로그인한 사용자가 정말 그 카페 소속인지 서버에서 한 번 더 확인해야 합니다.


### 코드로 보면 어떻게 될까요
흐름은 간단합니다.

1. 요청이 시작되면 테넌트를 알아내서 "현재 테넌트"로 저장해 둡니다.
2. 데이터를 꺼내는 코드는 저장해 둔 "현재 테넌트"를 알아서 씁니다.
3. 요청이 끝나면 "현재 테넌트"를 꼭 지웁니다.

Java 웹 서버는 보통 요청 하나를 스레드 하나가 처리합니다.
그래서 "현재 테넌트"를 `ThreadLocal`에 많이 저장하는데요. `ThreadLocal`은 스레드마다 따로 값을 가지는 변수라서, 동시에 들어온 요청끼리 값이 섞이지 않습니다.

``` java
import java.util.*;

public class TenantDemo {

    // 1) 현재 요청의 테넌트를 담아두는 곳
    static final class TenantContext {
        private static final ThreadLocal<String> CURRENT = new ThreadLocal<>();

        static void set(String tenantId) { CURRENT.set(tenantId); }

        static String require() {
            String id = CURRENT.get();
            if (id == null) throw new IllegalStateException("테넌트가 지정되지 않았습니다.");
            return id;
        }

        static void clear() { CURRENT.remove(); }
    }

    // 2) 공유 테이블 (모든 카페의 주문이 한 곳에)
    record Order(String tenantId, String item, int price) { }

    static final List<Order> ORDERS = List.of(
        new Order("cafe_a", "아메리카노", 4500),
        new Order("cafe_a", "라떼", 5000),
        new Order("cafe_b", "아메리카노", 4000)
    );

    // 3) 저장소: 테넌트 조건을 항상 자동으로 붙인다
    static List<Order> findMyOrders() {
        String tenantId = TenantContext.require();
        return ORDERS.stream()
                .filter(o -> o.tenantId().equals(tenantId))
                .toList();
    }

    // 4) 요청 처리: 시작할 때 테넌트를 정하고, 끝나면 반드시 지운다
    static void handleRequest(String host) {
        String tenantId = host.split("\\.")[0];   // cafe_a.example.com -> cafe_a
        TenantContext.set(tenantId);
        try {
            System.out.println(tenantId + " 주문: " + findMyOrders());
        } finally {
            TenantContext.clear();
        }
    }

    public static void main(String[] args) {
        handleRequest("cafe_a.example.com");
        handleRequest("cafe_b.example.com");

        try {
            findMyOrders();   // 테넌트 없이 호출
        } catch (IllegalStateException e) {
            System.out.println("오류: " + e.getMessage());
        }
    }
}
```

```
cafe_a 주문: [Order[tenantId=cafe_a, item=아메리카노, price=4500], Order[tenantId=cafe_a, item=라떼, price=5000]]
cafe_b 주문: [Order[tenantId=cafe_b, item=아메리카노, price=4000]]
오류: 테넌트가 지정되지 않았습니다.
```
(Java 17 이상이면 `java TenantDemo.java`로 바로 실행해 볼 수 있습니다.)

여기서 봐야 할 건 세 가지입니다.

`findMyOrders()`는 테넌트를 파라미터로 받지 않고 `TenantContext`에서 꺼내 씁니다.
메서드마다 테넌트를 넘기다 보면 언젠가 하나는 빠뜨리게 되는데, 이렇게 하면 그럴 일이 줄어듭니다.

테넌트가 없을 때는 전체 데이터를 돌려주지 않고 에러를 냅니다.
조용히 전부 보여주는 것보다 에러가 나는 게 훨씬 안전합니다.

마지막으로 `finally`에서 `clear()`를 합니다. 이건 아래 [주의할 점](#주의할-점은-뭐가-있을까요)에서 설명하겠습니다.

#### Spring에서는요?
실제 Spring 서버에서는 보통 역할을 이렇게 나눕니다.

* Filter나 Interceptor에서 요청이 시작될 때 `TenantContext.set()`, 끝날 때 `clear()`를 합니다.
* ①, ② 방식(DB나 스키마를 나눈 경우)은 `AbstractRoutingDataSource`를 상속해서 현재 테넌트에 맞는 DB 연결을 고르게 합니다.

``` java
// 개념 코드: 현재 테넌트 값을 DataSource 선택 키로 사용
public class TenantRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return TenantContext.require();   // "cafe_a" -> cafe_a 용 DataSource
    }
}
```

* ③ 방식(공유 테이블)은 Hibernate의 멀티테넌시 기능이나 PostgreSQL의 Row Level Security 같은 DB 기능으로 `tenant_id` 조건을 자동으로 붙이기도 합니다.


### 테넌트마다 동작이 다르면 어떻게 할까요
같은 서비스라도 카페마다 규칙이 다를 수 있습니다. 예를 들어 A 카페는 선불, B 카페는 후불인 경우입니다.
처음에는 이렇게 쓰기 쉬운데요.

```java
// 테넌트가 늘수록 if 가 끝없이 늘어남
if (tenantId.equals("cafe_a")) { ... }
else if (tenantId.equals("cafe_b")) { ... }
```

카페가 늘어날 때마다 `if`도 같이 늘어나서 금방 감당이 안 됩니다.

차이가 단순하면 카페별 설정값으로 빼면 됩니다. (`payment.mode = PREPAID` 같은 식)
로직 자체가 다르면 인터페이스를 하나 만들고 카페별로 구현체를 둔 다음, 실행할 때 맞는 구현체를 골라 씁니다.
이게 [Strategy 패턴](/architecture/strategy-pattern/)입니다.

그리고 설정이 잘못된 카페가 있으면 서비스 도중에 터지게 두지 말고, 서버가 뜰 때 검사해서 아예 시작을 막는 게 좋습니다.
이걸 fail-fast라고 합니다.


### 주의할 점은 뭐가 있을까요
**1. 컨텍스트를 안 지우는 경우**

웹 서버는 스레드를 새로 만들지 않고 돌려 씁니다(스레드 풀).
`clear()`를 안 하면 다음 요청이 같은 스레드를 받았을 때 이전 요청의 테넌트가 그대로 남아 있습니다.
B 카페 요청인데 A 카페 데이터가 나갈 수 있다는 뜻입니다. 그래서 꼭 `finally`에서 지워야 합니다.

**2. 비동기나 배치 작업에서 테넌트가 사라지는 경우**

`@Async`, 스케줄러, 새로 만든 스레드에는 `ThreadLocal` 값이 따라가지 않습니다.
다른 스레드로 일을 넘길 때는 테넌트도 직접 같이 넘겨줘야 합니다.

**3. `tenant_id` 조건을 빠뜨리는 경우 (③ 방식)**

SQL을 직접 쓸 때 가장 많이 나는 사고입니다.
공통 코드에서 자동으로 붙이게 하거나, 테스트로 확인하는 게 좋습니다.

**4. 캐시 키에 테넌트를 안 넣는 경우**

`cache["menu"]`처럼 저장하면 A 카페 메뉴가 B 카페 화면에 나올 수 있습니다.
`cache["cafe_a:menu"]`처럼 키에 테넌트를 넣어야 합니다.

**5. 한 테넌트 때문에 전체가 느려지는 경우**

자원을 같이 쓰다 보니 한 카페가 요청을 엄청 보내면 다른 카페까지 느려집니다. 이걸 Noisy Neighbor(시끄러운 이웃)라고 부릅니다.
카페별로 요청 수를 제한하거나, 큰 고객은 따로 빼서 해결합니다.


## 정리
멀티테넌트는 서버와 코드는 같이 쓰고, 데이터는 확실히 나누는 구조입니다.
데이터를 나누는 방법은 DB 분리, 스키마 분리, 공유 테이블 + `tenant_id` 세 가지가 있고, 비용과 안전함 중에 뭘 더 중요하게 볼지에 따라 고릅니다.
코드에서는 요청이 시작될 때 테넌트를 정해서 저장하고, 데이터 꺼낼 때 그걸 쓰고, 끝나면 지우는 흐름만 기억하면 됩니다.


## 참고
- [Microsoft Azure - 멀티테넌트 SaaS 데이터베이스 테넌시 패턴](https://learn.microsoft.com/ko-kr/azure/azure-sql/database/saas-tenancy-app-design-patterns)
- [Spring Framework - AbstractRoutingDataSource](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/datasource/lookup/AbstractRoutingDataSource.html)
- [Hibernate ORM - Multitenancy](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#multitenacy)
