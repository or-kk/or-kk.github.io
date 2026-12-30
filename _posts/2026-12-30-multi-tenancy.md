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

## 한 줄 요약
> **멀티테넌트(Multi-tenancy)** 는 하나의 애플리케이션(서버·DB)으로 **여러 고객(테넌트)을 동시에** 서비스하면서, 각 고객의 데이터와 설정은 **서로 보이지 않게 분리**하는 구조입니다.

- **테넌트(Tenant)**: 서비스를 쓰는 고객 단위. 회사, 매장, 학교, 병원 등 "데이터를 따로 가져야 하는 단위"
- 반대 개념은 **싱글테넌트**: 고객마다 서버와 DB를 따로 하나씩 띄우는 방식

### 비유: 아파트

| | 싱글테넌트 | 멀티테넌트 |
|---|---|---|
| 비유 | 단독주택 여러 채 | 아파트 한 동 |
| 공유하는 것 | 없음 | 건물·엘리베이터·관리실(=서버, 코드, 인프라) |
| 분리되는 것 | 전부 | 각 집 내부(=데이터, 설정) |
| 비용 | 고객 수만큼 늘어남 | 함께 나눠 씀 |

---

## 왜 필요한가
카페 주문 서비스를 만든다고 생각해 봅시다. 카페 A, B, C... 가 가입합니다.

**싱글테넌트로 하면**
- 카페가 100개면 서버 100대, DB 100개를 운영해야 합니다.
- 버그 하나를 고쳐도 100번 배포해야 합니다.
- 손님이 적은 카페의 서버는 대부분 놀고 있습니다.

**멀티테넌트로 하면**
- 서버 한 벌로 모든 카페를 처리합니다. → **운영·배포 비용 감소**
- 한 번 배포하면 모든 카페에 반영됩니다. → **일관된 버전 관리**
- 자원을 함께 쓰니 효율적입니다. → **확장성**

그래서 SaaS(Slack, Notion, Shopify 등) 대부분이 멀티테넌트 구조입니다.

대신 **"A 카페가 B 카페의 주문을 보면 안 된다"** 는 것을 코드와 DB 설계로 반드시 보장해야 합니다. 멀티테넌트에서 가장 중요한 숙제가 바로 이 **격리(Isolation)** 입니다.

---

## 데이터를 나누는 3가지 방식

### ① 테넌트마다 DB를 따로 (Database per Tenant)
```
cafe_a_db    cafe_b_db    cafe_c_db
```
- 👍 격리가 가장 확실함. 백업·복구·삭제도 테넌트 단위로 쉬움
- 👎 테넌트가 늘수록 DB 관리 부담 증가, 비용 높음
- 언제: 데이터 격리 요구가 강한 경우(금융·의료), 대형 고객

### ② 같은 DB, 테넌트마다 스키마를 따로 (Schema per Tenant)
```
shop_db
 ├─ cafe_a.orders
 ├─ cafe_b.orders
 └─ cafe_c.orders
```
- 👍 격리 수준과 관리 비용의 중간
- 👎 테이블 구조를 바꾸면(마이그레이션) 모든 스키마에 적용해야 함
- 언제: 테넌트 수가 수십~수백 정도로 관리 가능한 경우

### ③ 테이블을 공유하고 `tenant_id` 컬럼으로 구분 (Shared Schema)
```sql
CREATE TABLE orders (
  id        INTEGER PRIMARY KEY,
  tenant_id TEXT    NOT NULL,   -- 어느 카페의 주문인지
  item      TEXT    NOT NULL,
  price     INTEGER NOT NULL
);
CREATE INDEX idx_orders_tenant ON orders (tenant_id);
```

| id | tenant_id | item | price |
|---|---|---|---|
| 1 | cafe_a | 아메리카노 | 4500 |
| 2 | cafe_a | 라떼 | 5000 |
| 3 | cafe_b | 아메리카노 | 4000 |

```sql
-- ✅ 카페 A의 주문만
SELECT item, price FROM orders WHERE tenant_id = 'cafe_a';
-- 아메리카노 4500 / 라떼 5000

-- ❌ WHERE 를 빠뜨리면 다른 카페 주문까지 전부 나온다
SELECT item, price FROM orders;
-- 아메리카노 4500 / 라떼 5000 / 아메리카노 4000
```
- 👍 비용이 가장 적고, 테넌트 추가가 쉬움(행만 추가)
- 👎 **쿼리에 `tenant_id` 조건 하나만 빠뜨려도 데이터가 섞여 보임** → 사고 위험이 가장 큼
- 언제: 테넌트가 아주 많고 작은 경우(소규모 SaaS)

### 한눈에 비교

| | ① DB 분리 | ② 스키마 분리 | ③ 공유 테이블 |
|---|---|---|---|
| 격리 수준 | 높음 | 중간 | 낮음(코드로 보장) |
| 비용 | 높음 | 중간 | 낮음 |
| 테넌트 추가 | DB 생성 | 스키마 생성 | 행 추가 |
| 스키마 변경 | DB마다 | 스키마마다 | 한 번 |
| 실수했을 때 위험 | 낮음 | 낮음 | **높음** |

실무에서는 섞어 쓰기도 합니다. 예) 일반 고객은 ③, 큰 고객만 ①.

---

## 요청이 어느 테넌트인지 알아내기
서버는 요청이 들어올 때마다 "이건 어느 카페 요청인가?"를 먼저 정해야 합니다.

| 방법 | 예시 |
|---|---|
| 서브도메인 | `cafe-a.myshop.com` |
| URL 경로 | `/cafe-a/orders` |
| HTTP 헤더 | `X-Tenant-Id: cafe_a` |
| 로그인 토큰(JWT) | 토큰 안에 `tenant_id` 클레임 |

⚠️ 헤더나 URL은 사용자가 마음대로 바꿀 수 있습니다. **로그인한 사용자가 정말 그 테넌트 소속인지 서버에서 검증**해야 합니다.

---

## 코드로 보는 흐름
핵심은 3단계입니다.
1. 요청 **시작**: 테넌트를 알아내서 "현재 테넌트"로 저장
2. 요청 **처리**: 데이터 접근 코드가 "현재 테넌트"를 자동으로 사용
3. 요청 **종료**: "현재 테넌트"를 **반드시 지움**

Java 웹 서버는 보통 요청 하나를 스레드 하나가 처리하므로, "현재 테넌트"를 `ThreadLocal`(스레드마다 따로 가지는 변수)에 저장하는 방식을 많이 씁니다.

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
(Java 17 이상에서 `java TenantDemo.java` 로 바로 실행할 수 있습니다.)

포인트
- 업무 코드(`findMyOrders`)는 테넌트를 **인자로 받지 않습니다**. 컨텍스트에서 꺼내 씁니다. → 개발자가 조건을 빠뜨릴 여지를 줄임
- 테넌트가 없으면 **조용히 전체를 돌려주지 않고 에러**를 냅니다. → 안전한 기본값(fail-safe)
- `finally` 에서 `clear()` 합니다. → 아래 "주의할 점" 1번 참고

### Spring에서는?
실제 Spring 서버에서는 보통 이렇게 나눕니다.
- **Filter / Interceptor**: 요청 시작 시 테넌트 결정 → `TenantContext.set()`, 끝나면 `clear()`
- **②, ① 방식(스키마·DB 분리)**: `AbstractRoutingDataSource` 를 상속해서 "현재 테넌트에 맞는 DB 연결"을 고르게 함

``` java
// 개념 코드: 현재 테넌트 값을 DataSource 선택 키로 사용
public class TenantRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return TenantContext.require();   // "cafe_a" -> cafe_a 용 DataSource
    }
}
```
- **③ 방식(공유 테이블)**: Hibernate의 멀티테넌시 기능, 또는 DB 자체 기능(PostgreSQL의 Row Level Security)으로 `tenant_id` 조건을 자동 적용하기도 합니다.

---

## 테넌트마다 다르게 동작해야 할 때
같은 서비스라도 카페마다 규칙이 다를 수 있습니다. 예) A 카페는 선불, B 카페는 후불.

```java
// ❌ 테넌트가 늘수록 if 가 끝없이 늘어남
if (tenantId.equals("cafe_a")) { ... }
else if (tenantId.equals("cafe_b")) { ... }
```

✅ 대신 **설정**이나 **전략(Strategy) 패턴**으로 분리합니다.
- 단순한 차이 → 테넌트별 **설정값**(예: `payment.mode = PREPAID`)
- 로직 자체가 다름 → 인터페이스 하나에 테넌트별 **구현체**를 두고, 실행 시점에 테넌트에 맞는 구현체를 선택

또 설정이 잘못된 테넌트는 서비스 도중 터지게 두지 말고, **서버가 시작될 때 검사해서 기동을 막는 것(fail-fast)** 이 좋습니다.

---

## 주의할 점 (자주 하는 실수)
1. **컨텍스트 정리 누락**
   웹 서버는 스레드를 재사용(스레드 풀)합니다. `clear()` 를 안 하면 **다음 요청이 이전 요청의 테넌트로 처리**될 수 있습니다. → 반드시 `finally` 에서 정리
2. **비동기·배치 작업에서 테넌트 유실**
   `@Async`, 스케줄러, 새 스레드에서는 `ThreadLocal` 값이 따라가지 않습니다. 작업을 넘길 때 테넌트를 명시적으로 전달해야 합니다.
3. **`tenant_id` 조건 누락** (③ 방식)
   직접 작성한 SQL에서 가장 흔한 사고. 공통 레이어에서 자동으로 붙이거나, 테스트로 검증
4. **캐시 키에 테넌트 미포함**
   `cache["menu"]` 로 저장하면 A 카페 메뉴가 B 카페에 보일 수 있음 → `cache["cafe_a:menu"]`
5. **Noisy Neighbor (시끄러운 이웃)**
   한 테넌트가 자원을 과도하게 쓰면 다른 테넌트까지 느려짐 → 테넌트별 요청 제한(rate limit), 큰 고객은 분리

---

## 정리
- 멀티테넌트 = **공유해서 아끼고(서버·코드), 데이터는 확실히 나누는(격리)** 구조
- 데이터 분리 방식: **DB 분리 / 스키마 분리 / 공유 테이블 + `tenant_id`**, 격리 수준과 비용의 트레이드오프
- 코드 흐름: **요청 시작 시 테넌트 결정 → 컨텍스트에 저장 → 데이터 접근 시 자동 사용 → 종료 시 정리**
- 테넌트별 차이는 `if` 대신 **설정 / Strategy 패턴**으로

## 참고
- [Microsoft Azure - 멀티테넌트 SaaS 데이터베이스 테넌시 패턴](https://learn.microsoft.com/ko-kr/azure/azure-sql/database/saas-tenancy-app-design-patterns)
- [Spring Framework - AbstractRoutingDataSource](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/datasource/lookup/AbstractRoutingDataSource.html)
- [Hibernate ORM - Multitenancy](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#multitenacy)
