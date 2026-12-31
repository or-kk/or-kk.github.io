---
title: "MyBatis와 JPA는 뭐가 다를까"
excerpt: "SQL을 내가 쓰는 MyBatis, SQL을 대신 만들어주는 JPA"

categories:
  - Architecture
tags:
  - [Architecture, Java, MyBatis, JPA]

permalink: /architecture/mybatis-vs-jpa/

toc: true
toc_sticky: true

date: 2026-12-31
last_modified_at: 2026-12-31
---

## MyBatis와 JPA
Java 서버에서 DB를 다룰 때 가장 많이 쓰는 게 MyBatis와 JPA인데요.
둘 다 "DB 테이블의 데이터를 Java 객체로 주고받는 일"을 도와주는 도구입니다.
한 프로젝트에서 둘을 같이 쓰는 경우도 꽤 있어서, 각각 어떤 방식인지와 같이 쓸 때 조심할 점까지 알아보겠습니다.

한 줄로 차이를 말하면 이렇습니다.
MyBatis는 **SQL을 내가 직접 쓰고**, 결과를 객체에 담는 걸 도와줍니다.
JPA는 **객체만 다루면 SQL을 대신 만들어**줍니다.


### 왜 이런 도구가 필요할까요
아무 도구 없이 Java 기본 기능(JDBC)만으로 메뉴 하나를 조회하면 이렇게 됩니다.

```java
// 개념 코드: JDBC 로 직접 조회
String sql = "SELECT name, price FROM menu WHERE id = ?";
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setLong(1, 1L);
    try (ResultSet rs = ps.executeQuery()) {
        if (rs.next()) {
            Menu menu = new Menu(rs.getString("name"), rs.getInt("price"));
        }
    }
}
```

조회 하나에 커넥션 열고, 파라미터 넣고, 결과를 한 칸씩 꺼내서 객체에 옮겨 담는 코드가 매번 들어갑니다.
테이블이 수십 개면 이런 코드가 수백 개가 되는데요.
이 반복을 줄이는 방법이 크게 두 갈래로 나뉜 게 MyBatis와 JPA입니다.

예제는 카페 메뉴 테이블 하나로 보겠습니다. (H2 DB로 직접 돌려본 코드와 결과입니다.)


### MyBatis: SQL은 내가 쓴다
MyBatis는 SQL Mapper라고 부릅니다. SQL은 개발자가 XML에 직접 쓰고, MyBatis는 그 SQL을 실행해서 결과를 객체에 담아주는 일을 합니다.

Java 쪽에는 인터페이스만 만듭니다.

```java
public interface MenuMapper {
    List<MenuDto> search(@Param("category") String category,
                         @Param("maxPrice") Integer maxPrice);
}
```

SQL은 XML에 씁니다. 인터페이스의 메서드 이름과 XML의 `id`가 연결됩니다.

```xml
<select id="search" resultType="demo.MenuDto">
    SELECT name, price
      FROM menu
    <where>
        <if test="category != null">
            AND category = #{category}
        </if>
        <if test="maxPrice != null">
            AND price &lt;= #{maxPrice}
        </if>
    </where>
     ORDER BY price
</select>
```

`<where>`, `<if>`는 조건에 따라 SQL을 바꿔주는 기능(동적 SQL)입니다.
값이 `null`이면 그 조건은 아예 빠지고, `<where>`가 맨 앞의 `AND`도 알아서 정리해 줍니다.

```java
System.out.println("전체: " + mapper.search(null, null));
System.out.println("커피: " + mapper.search("커피", null));
System.out.println("커피, 4900원 이하: " + mapper.search("커피", 4900));
```

```
전체: [아메리카노(4800), 라떼(5000), 치즈케이크(6000)]
커피: [아메리카노(4800), 라떼(5000)]
커피, 4900원 이하: [아메리카노(4800)]
```

(XML 안에서는 `<`가 태그로 읽히기 때문에 `<=`를 `&lt;=`로 씁니다.)

SQL을 그대로 쓰니까 실행되는 쿼리가 눈에 보이고, 복잡한 조인이나 통계 쿼리, DB 전용 문법도 마음대로 쓸 수 있습니다.
대신 단순한 저장, 수정 같은 것도 전부 SQL로 써야 해서 쿼리 양이 많아지고, 컬럼 하나가 바뀌면 관련된 SQL을 다 찾아서 고쳐야 합니다.


### JPA: 객체만 다루면 SQL은 알아서
JPA는 ORM(Object Relational Mapping)이라고 부릅니다. 클래스와 테이블을 연결해 두면 SQL을 대신 만들어 줍니다.
JPA는 규칙(표준)의 이름이고, 실제로 일하는 구현체는 보통 Hibernate입니다.

먼저 클래스에 "이건 menu 테이블이다"라고 표시합니다. 이런 클래스를 엔티티(Entity)라고 부릅니다.

```java
import jakarta.persistence.*;

@Entity
@Table(name = "menu")
public class Menu {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private int price;
    private String category;

    protected Menu() { }   // JPA 가 객체를 만들 때 쓰는 기본 생성자

    public Menu(String name, int price, String category) {
        this.name = name;
        this.price = price;
        this.category = category;
    }

    public void changePrice(int price) { this.price = price; }

    public Long getId() { return id; }
    public String getName() { return name; }
    public int getPrice() { return price; }
    public String getCategory() { return category; }

    @Override
    public String toString() { return name + "(" + price + ")"; }
}
```

저장할 때는 객체를 넘기기만 하면 됩니다.

```java
em.persist(new Menu("아메리카노", 4500, "커피"));
```

```
Hibernate: insert into menu (category,name,price,id) values (?,?,?,default)
```

INSERT 문은 한 줄도 안 썼는데 Hibernate가 만들어서 실행했습니다.

더 신기한 건 수정입니다.

```java
em.getTransaction().begin();
Menu americano = em.find(Menu.class, 1L);
americano.changePrice(4800);          // update 를 호출하지 않는다
em.getTransaction().commit();          // 커밋할 때 바뀐 걸 알아서 UPDATE
```

```
Hibernate: select m1_0.id,m1_0.category,m1_0.name,m1_0.price from menu m1_0 where m1_0.id=?
Hibernate: update menu set category=?,name=?,price=? where id=?
```

객체의 가격만 바꿨는데 커밋할 때 UPDATE가 나갔습니다.
JPA는 조회한 객체를 기억해 두었다가(영속성 컨텍스트), 커밋할 때 처음 상태와 비교해서 바뀐 게 있으면 UPDATE를 만들어 보냅니다.
이걸 변경 감지(Dirty Checking)라고 합니다.

Spring에서는 Spring Data JPA를 같이 쓰는 경우가 많은데요. 인터페이스에 메서드 이름만 규칙대로 지으면 조회 쿼리까지 만들어 줍니다.

```java
// 개념 코드: Spring Data JPA
public interface MenuRepository extends JpaRepository<Menu, Long> {
    List<Menu> findByCategory(String category);   // WHERE category = ? 로 만들어줌
}
```

SQL을 거의 안 쓰니 단순한 CRUD는 아주 빠르게 만들 수 있고, 컬럼이 바뀌어도 엔티티만 고치면 됩니다.
대신 SQL이 눈에 안 보이다 보니 생각보다 쿼리가 많이 나가는 일이 생깁니다.
대표적인 게 N+1 문제인데, 목록 1번 조회했는데 연관된 데이터를 꺼낼 때마다 쿼리가 하나씩 더 나가서 N번이 추가로 실행되는 경우입니다.
그래서 JPA를 쓸 때는 `show_sql` 같은 설정으로 실제 나가는 쿼리를 꼭 확인하는 게 좋습니다.


### QueryDSL은 뭔가요
JPA에서 메서드 이름만으로 표현하기 힘든 복잡한 조회는 QueryDSL을 같이 쓰기도 합니다.
쿼리를 문자열이 아니라 Java 코드로 조립하는 도구입니다.

```java
// 개념 코드: QueryDSL
List<Menu> result = queryFactory
        .selectFrom(menu)
        .where(menu.category.eq("커피"),
               menu.price.loe(4900))
        .orderBy(menu.price.asc())
        .fetch();
```

`menu.price` 같은 건 엔티티를 보고 자동으로 만들어진 클래스(Q클래스)라서, 컬럼 이름을 잘못 쓰면 실행하기 전에 컴파일 에러로 알 수 있습니다.
조건이 `null`이면 빼는 것도 쉬워서, MyBatis의 동적 SQL 같은 일을 Java 코드로 하는 셈입니다.


### 그럼 뭘 써야 할까요
정답은 없고 상황에 따라 다릅니다.

MyBatis가 잘 맞는 경우
* 조인이 많고 복잡한 조회, 통계나 리포트용 쿼리
* 이미 SQL이 잔뜩 있는 오래된 시스템이나, DBA가 쿼리를 관리하는 곳
* SQL 튜닝을 세밀하게 해야 하는 곳

JPA가 잘 맞는 경우
* 저장, 수정, 삭제 같은 단순한 CRUD가 대부분인 곳
* 새로 시작하는 프로젝트, 도메인 객체 중심으로 설계하는 곳

그래서 한 프로젝트에서 둘을 같이 쓰기도 합니다.
기본적인 저장과 수정은 JPA로 하고, 복잡한 조회나 기존 SQL은 MyBatis로 두는 식입니다.


### 같이 쓸 때 조심할 점
같이 쓸 때 제일 헷갈리는 게 있는데요. **JPA로 바꾼 값이 MyBatis에서는 안 보이는 경우**입니다.

앞에서 JPA는 바뀐 걸 기억해 뒀다가 커밋할 때 UPDATE를 보낸다고 했습니다.
즉 커밋 전까지는 그 변경이 아직 DB에 가지 않은 상태입니다.
그런데 MyBatis는 JPA가 기억하고 있는 건 모르고 DB에 바로 SQL을 보냅니다.

같은 트랜잭션(같은 커넥션) 안에서 JPA로 라떼 가격을 바꾸고, 바로 MyBatis로 읽어봤습니다.

```java
em.find(Menu.class, 2L).changePrice(5500);   // JPA 로 라떼 가격 변경

// 같은 트랜잭션에서 MyBatis 로 조회
System.out.println("flush 전 MyBatis 조회: " + mapper.findPrice("라떼"));

em.flush();   // JPA 가 모아둔 변경을 지금 DB 로 보낸다

System.out.println("flush 후 MyBatis 조회: " + mapper.findPrice("라떼"));
```

```
flush 전 MyBatis 조회: 5000
Hibernate: update menu set category=?,name=?,price=? where id=?
flush 후 MyBatis 조회: 5500
```

`flush()` 전에는 UPDATE가 아직 안 나가서 MyBatis는 예전 가격 5000을 읽습니다.
`flush()`를 하면 그때 UPDATE가 나가고, 그다음부터는 MyBatis도 5500을 읽습니다.
에러 없이 틀린 값이 나오는 거라 찾기도 어렵습니다.

그래서 JPA로 바꾼 직후에 같은 데이터를 MyBatis로 읽어야 한다면, 그 전에 `flush()`를 해주거나 Spring Data JPA의 `saveAndFlush()`를 씁니다.
(JPA 자기 쿼리(JPQL)를 실행할 때는 Hibernate가 알아서 먼저 flush 해주지만, MyBatis는 Hibernate를 거치지 않기 때문에 그런 처리가 없습니다.)

참고로 Spring에서는 둘이 같은 DataSource를 쓰고 트랜잭션 매니저가 `JpaTransactionManager`이면, `@Transactional` 안에서 MyBatis도 JPA와 같은 커넥션, 같은 트랜잭션을 씁니다.
그래서 위 예제와 똑같은 상황이 그대로 생깁니다.


## 정리
* MyBatis는 SQL을 직접 쓰고 결과를 객체에 담아주는 SQL Mapper입니다. 쿼리가 눈에 보이고 복잡한 SQL에 강합니다.
* JPA는 객체와 테이블을 연결해 두면 SQL을 대신 만들어주는 ORM입니다. 값만 바꿔도 커밋할 때 UPDATE가 나갑니다(변경 감지).
* QueryDSL은 JPA에서 복잡한 조회를 Java 코드로 조립하게 해줍니다.
* 둘을 같이 쓸 때는 JPA 변경이 커밋이나 `flush()` 전까지 DB에 안 가 있다는 걸 기억해야 합니다.


## 참고
* [MyBatis 3 문서 - 동적 SQL](https://mybatis.org/mybatis-3/ko/dynamic-sql.html)
* [Hibernate ORM 문서](https://hibernate.org/orm/documentation/)
* [Spring Data JPA 문서](https://docs.spring.io/spring-data/jpa/reference/)
