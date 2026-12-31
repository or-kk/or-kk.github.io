---
title: "Strategy 패턴 알아보기"
excerpt: "if-else 대신 전략을 갈아끼우는 Strategy 패턴"

categories:
  - Architecture
tags:
  - [Architecture, Design Pattern]

permalink: /architecture/strategy-pattern/

toc: true
toc_sticky: true

date: 2026-12-30
last_modified_at: 2026-12-31
---

## Strategy 패턴
[멀티테넌트 글](/architecture/multi-tenancy/)을 정리하면서 고객마다 동작이 다를 때 `if` 대신 Strategy 패턴을 쓴다는 이야기가 나왔는데요.
이번에는 그 Strategy 패턴이 무엇인지 알아보겠습니다.

Strategy 패턴은 GoF 디자인 패턴 중 하나로, 같은 일을 하는 여러 방법(알고리즘)을 각각 클래스로 나누고
실행 중에 필요한 것을 골라서 끼워 쓰는 패턴입니다.
게임에서 상황에 따라 무기를 바꿔 드는 것과 비슷하다고 생각하면 편합니다.


### 왜 필요할까요
카페 주문 서비스에서 결제를 처리한다고 해보겠습니다. 처음에는 보통 이렇게 작성하게 됩니다.

```java
public class Before {

    static int pay(String type, int price) {
        if (type.equals("CARD")) {
            System.out.println("카드 결제: " + price + "원");
            return price;
        } else if (type.equals("POINT")) {
            int discounted = (int) (price * 0.9);
            System.out.println("포인트 결제(10% 할인): " + discounted + "원");
            return discounted;
        } else if (type.equals("CASH")) {
            System.out.println("현금 결제: " + price + "원");
            return price;
        }
        throw new IllegalArgumentException("모르는 결제 방식: " + type);
    }

    public static void main(String[] args) {
        pay("CARD", 4500);
        pay("POINT", 4500);
    }
}
```

```
카드 결제: 4500원
포인트 결제(10% 할인): 4050원
```

지금은 문제없이 돌아갑니다. 그런데 결제 수단이 계속 늘어나면 어떻게 될까요?

* 간편결제, 쿠폰, 상품권이 추가될 때마다 `pay()` 안의 `else if` 가 길어집니다.
* 포인트 결제만 고치려고 해도 카드 결제 코드가 있는 같은 메서드를 건드려야 합니다.
* 결제 방식 하나만 따로 떼어서 테스트하기가 어렵습니다.

결국 하나의 메서드가 모든 경우를 다 알고 있어야 하는 구조가 문제입니다.


### 구조
Strategy 패턴은 세 가지로 나뉩니다.

* Strategy (전략 인터페이스): "결제한다"라는 공통 규칙
* Concrete Strategy (전략 구현체): 카드 결제, 포인트 결제처럼 실제 방법 하나하나
* Context (사용하는 쪽): 어떤 전략인지는 모른 채 인터페이스만 보고 호출하는 쪽

```
          Checkout (Context)
               │  uses
               ▼
       «interface» PaymentStrategy
          ▲          ▲          ▲
          │          │          │
   CardPayment  PointPayment  CashPayment
```


### 코드로 바꿔보기
위의 결제 코드를 Strategy 패턴으로 바꿔보겠습니다.

```java
public class StrategyDemo {

    // 1. 전략 인터페이스
    interface PaymentStrategy {
        String type();
        int pay(int price);
    }

    // 2. 전략 구현체들
    static class CardPayment implements PaymentStrategy {
        public String type() { return "CARD"; }
        public int pay(int price) {
            System.out.println("카드 결제: " + price + "원");
            return price;
        }
    }

    static class PointPayment implements PaymentStrategy {
        public String type() { return "POINT"; }
        public int pay(int price) {
            int discounted = (int) (price * 0.9);
            System.out.println("포인트 결제(10% 할인): " + discounted + "원");
            return discounted;
        }
    }

    static class CashPayment implements PaymentStrategy {
        public String type() { return "CASH"; }
        public int pay(int price) {
            System.out.println("현금 결제: " + price + "원");
            return price;
        }
    }

    // 3. 전략을 사용하는 쪽 (Context)
    static class Checkout {
        private final PaymentStrategy strategy;

        Checkout(PaymentStrategy strategy) {
            this.strategy = strategy;
        }

        void order(String item, int price) {
            System.out.print(item + " 주문 -> ");
            strategy.pay(price);
        }
    }

    public static void main(String[] args) {
        new Checkout(new CardPayment()).order("아메리카노", 4500);
        new Checkout(new PointPayment()).order("아메리카노", 4500);
    }
}
```

```
아메리카노 주문 -> 카드 결제: 4500원
아메리카노 주문 -> 포인트 결제(10% 할인): 4050원
```

`Checkout` 은 지금 쓰는 게 카드인지 포인트인지 모릅니다. `PaymentStrategy` 의 `pay()` 를 부를 뿐입니다.
그래서 새로운 결제 수단이 생겨도 클래스 하나만 추가하면 되고 `Checkout` 은 고칠 필요가 없습니다.

이게 OCP(개방-폐쇄 원칙)에서 말하는 "확장에는 열려 있고, 수정에는 닫혀 있다"는 의미입니다.


### 실행 중에 전략 고르기
실제 서비스에서는 요청이 들어와야 어떤 결제 수단인지 알 수 있는데요.
이럴 때는 전략들을 `Map` 에 미리 등록해 두고 키로 꺼내 쓰는 방법을 많이 사용합니다.

```java
import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;

public class StrategyRegistry {

    interface PaymentStrategy {
        String type();
        int pay(int price);
    }

    record SimplePayment(String type, String label, double rate) implements PaymentStrategy {
        public int pay(int price) {
            int amount = (int) (price * rate);
            System.out.println(label + ": " + amount + "원");
            return amount;
        }
    }

    static class PaymentService {
        private final Map<String, PaymentStrategy> strategies;

        PaymentService(List<PaymentStrategy> list) {
            this.strategies = list.stream()
                    .collect(Collectors.toMap(PaymentStrategy::type, Function.identity()));
        }

        int pay(String type, int price) {
            PaymentStrategy strategy = strategies.get(type);
            if (strategy == null) {
                throw new IllegalArgumentException("모르는 결제 방식: " + type);
            }
            return strategy.pay(price);
        }
    }

    public static void main(String[] args) {
        PaymentService service = new PaymentService(List.of(
                new SimplePayment("CARD", "카드 결제", 1.0),
                new SimplePayment("POINT", "포인트 결제(10% 할인)", 0.9),
                new SimplePayment("CASH", "현금 결제", 1.0)
        ));

        service.pay("CARD", 4500);
        service.pay("POINT", 4500);
        try {
            service.pay("BITCOIN", 4500);
        } catch (IllegalArgumentException e) {
            System.out.println("오류: " + e.getMessage());
        }
    }
}
```

```
카드 결제: 4500원
포인트 결제(10% 할인): 4050원
오류: 모르는 결제 방식: BITCOIN
```

`if-else` 가 `Map` 조회 한 줄로 바뀌었습니다. 등록되지 않은 키가 들어오면 바로 에러를 내도록 해서
엉뚱한 결제가 조용히 처리되는 일도 막았습니다.

멀티테넌트에서 고객마다 처리 방식이 다를 때도 똑같이 적용할 수 있습니다.
키를 결제 수단 대신 테넌트 ID로 두면 "이 고객은 이 전략" 처럼 고를 수 있게 됩니다.


### Spring에서는
Spring을 쓰면 등록하는 부분을 직접 하지 않아도 됩니다.
같은 인터페이스를 구현한 Bean 들을 `List` 로 주입받을 수 있기 때문인데요.

```java
// 개념 코드
@Component
class CardPayment implements PaymentStrategy { ... }

@Component
class PointPayment implements PaymentStrategy { ... }

@Service
class PaymentService {
    private final Map<String, PaymentStrategy> strategies;

    // PaymentStrategy 를 구현한 Bean 이 전부 들어온다
    PaymentService(List<PaymentStrategy> list) {
        this.strategies = list.stream()
                .collect(Collectors.toMap(PaymentStrategy::type, Function.identity()));
    }
}
```

새 결제 수단을 추가할 때 `@Component` 붙인 클래스 하나만 만들면 자동으로 등록됩니다.


### 람다로 간단하게
전략에 메서드가 하나뿐이라면 클래스를 만들지 않고 람다로 넘길 수도 있습니다.
Java의 `Comparator` 가 대표적인 Strategy 패턴인데, 정렬 기준이라는 전략을 람다로 넘겨서 사용하고 있습니다.

```java
import java.util.function.IntUnaryOperator;

public class LambdaDemo {
    public static void main(String[] args) {
        IntUnaryOperator card  = price -> price;
        IntUnaryOperator point = price -> (int) (price * 0.9);

        System.out.println(card.applyAsInt(4500));
        System.out.println(point.applyAsInt(4500));
    }
}
```

```
4500
4050
```

로직이 짧을 때는 람다가 편하고, 길어지거나 다른 의존성이 필요하면 클래스로 빼는 편이 읽기 좋습니다.


### 결국 객체지향의 다형성 아닌가요?
여기까지 보면 "이거 그냥 인터페이스 만들고 구현체 여러 개 두는 거잖아?" 싶은데요. 맞습니다.
Strategy 패턴은 객체지향의 다형성을 그대로 쓴 것이고, 새로운 문법이나 기술은 하나도 없습니다.

그럼 왜 따로 이름이 있을까요?
객체지향은 도구이고, 디자인 패턴은 그 도구로 자주 만나는 문제를 푸는 방법에 이름을 붙여둔 것입니다.
Strategy 가 푸는 문제는 "같은 일을 하는 방법이 여러 개이고, 실행 중에 바꿔 끼워야 한다" 입니다.
이름이 있으니 "결제 방식은 Strategy 로 빼자" 한마디면 서로 같은 구조를 떠올릴 수 있습니다.

다만 다형성을 쓰는 방법에도 두 가지가 있어서, 그 중 어느 쪽인지가 Strategy 의 핵심입니다.

```java
// 1) 상속: 카페 종류마다 클래스를 나눈다
class CardCafe extends Cafe { ... }    // 결제 방식이 클래스에 박혀 있음

// 2) 조합: 카페가 결제 방식을 필드로 가지고 있다가 바꿔 끼운다
class Cafe {
    private PaymentStrategy payment;   // 바깥에서 넣어주고, 나중에 바꿀 수도 있음
}
```

상속으로 나누면 한 번 만든 객체의 동작은 바꿀 수 없고, 결제 방식과 할인 방식처럼 바뀌는 게 두 개만 돼도 클래스가 곱하기로 늘어납니다.
조합으로 두면 필요한 것만 끼우면 되고 실행 중에 바꿀 수도 있습니다. Strategy 는 이 조합 쪽입니다.
흔히 말하는 "상속보다 조합(Composition over Inheritance)" 원칙을 실제로 쓰는 모습이라고 보면 됩니다.
(같은 문제를 상속으로 푸는 패턴은 Template Method 라고 따로 있습니다.)

그리고 이미 매일 쓰고 있기도 합니다.
위에서 본 `Comparator` 로 정렬 기준을 넘기는 것도, Spring 에서 인터페이스 타입으로 의존성을 주입받는 것도 전부 같은 구조입니다.
너무 자연스럽게 쓰다 보니 패턴이라는 느낌이 안 들 뿐입니다.


### 장단점
장점
* 새 전략을 추가해도 기존 코드를 거의 건드리지 않습니다.
* 전략마다 클래스가 나뉘어 있어서 하나씩 테스트하기 쉽습니다.
* 실행 중에 전략을 바꿀 수 있습니다.

단점
* 클래스 수가 늘어납니다. 경우가 두세 개뿐이고 더 늘어날 일이 없다면 `if` 가 오히려 읽기 쉽습니다.
* 사용하는 쪽에서 어떤 전략들이 있는지는 알고 골라야 합니다.


### 비슷한 패턴과 헷갈릴 때
State 패턴도 구조가 거의 똑같아서 헷갈리는데요.
Strategy 는 바깥에서 "이 방법으로 해" 하고 골라주는 것이고,
State 는 객체가 자기 상태에 따라 스스로 동작을 바꾼다는 점이 다릅니다.
(주문 접수 → 제조 중 → 완료처럼 상태가 알아서 넘어가는 경우는 State 쪽입니다.)


### 정리
* 같은 일을 하는 여러 방법을 인터페이스 하나와 구현체들로 나눕니다.
* 사용하는 쪽은 인터페이스만 알고, 실제 구현은 바깥에서 넣어줍니다.
* 실행 중에 골라야 하면 `Map<키, 전략>` 으로 등록해 두고 꺼내 씁니다.
* 멀티테넌트에서 고객별로 동작이 다를 때 `if` 대신 쓰기 좋습니다.
* 결국 다형성을 상속이 아니라 조합으로 쓰는 방법에 이름을 붙인 것입니다.


### 참고
* [Refactoring Guru - Strategy](https://refactoring.guru/ko/design-patterns/strategy)
* [Java Comparator 문서](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Comparator.html)
