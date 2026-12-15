---
title: "Spring AOP 프록시(CGLIB) 동작 원리와 @Transactional 함정"
date: 2026-12-15 21:56:31 +0900
categories: [Programming]
tags: [spring, aop, cglib, proxy, transactional]
---

> 이 글은 AI가 작성하고 사람이 검토했습니다.

`@Transactional` 을 붙였는데 롤백이 안 된다. `@Async` 를 붙였는데 비동기로 안 돈다. `@Cacheable` 을 붙였는데 매번 DB를 조회한다.

세 문제 모두 **에러가 나지 않는다.** 그래서 운영 중에 데이터가 반만 저장된 걸 보고서야 알게 된다. 원인은 대부분 하나다. 이 어노테이션들은 전부 **AOP 프록시**로 동작하고, 프록시가 가로챌 수 없는 호출이 있기 때문이다.

이 글은 시간 측정 Aspect를 직접 만들면서 겪은 문제에서 출발한다. 그다음 CGLIB 프록시의 구조를 보고, 그 구조에서 `@Transactional` 함정이 어떻게 생기는지 사례별로 정리한다.

> 기준: Spring Boot 4.2, Spring Framework 7, Java 25

---

## AOP가 해결하는 문제

서비스 메서드 100개의 실행 시간을 재야 한다고 하자. AOP 없이 쓰면 이렇게 된다.

```java
public String order(String item) {
    long start = System.currentTimeMillis();      // ┐
    try {                                          // │ 부가 기능
        return /* 진짜 주문 로직 */;               // ← 핵심 기능
    } finally {                                    // │
        log(System.currentTimeMillis() - start);   // ┘
    }
}
```

같은 코드가 100번 반복된다. 측정 방식을 바꾸면 100곳을 고친다. 핵심 로직은 부가 코드에 묻힌다.

시간 측정·로그·트랜잭션·권한 확인처럼 여러 클래스에 걸쳐 반복되는 기능을 **횡단 관심사(cross-cutting concern)** 라고 한다. AOP는 이 코드를 한 클래스에 모으고, 적용할 위치는 규칙으로 정한다. **대상 클래스의 코드는 한 줄도 바뀌지 않는다.**

### 용어

| 용어 | 뜻 | 예 |
|---|---|---|
| **Aspect** | 부가 기능을 모은 클래스 | `TimeAspect` |
| **Advice** | 실행할 부가 코드 | 시간 측정 코드 |
| **Pointcut** | Advice를 적용할 위치의 조건 | `execution(* study.aop.order..*(..))` |
| **JoinPoint** | Advice가 끼어든 실제 메서드 호출 1건 | `order("book")` 호출 1번 |

### Pointcut 식 읽는 법

```
execution(  *        study.aop.order..*      (..)  )
           반환타입    패키지..메서드           파라미터
```

`..` 은 자리에 따라 뜻이 다르다.

| 기호 | 패키지 자리 | 파라미터 자리 |
|---|---|---|
| `*` | 이름 하나 아무거나 | 파라미터 1개, 아무 타입 |
| `..` | 이 패키지 + 모든 하위 패키지 | 파라미터 0개 이상, 아무 타입 |

그래서 위 식은 "`study.aop.order` 와 하위 패키지의 모든 클래스에서, 반환 타입·이름·파라미터가 아무거나인 메서드"다.

---

## 시간 측정 Aspect를 만들며 겪은 3가지 문제

대상은 이 서비스다.

```java
@Service
public class OrderService {

    public String order(String item) {
        sleep(100);
        if (item.equals("bad")) {
            throw new IllegalArgumentException("잘못된 상품: " + item);
        }
        return "주문 완료: " + item;
    }
}
```

### 문제 1: Aspect가 아예 실행되지 않는다

처음 작성한 코드다.

```java
@Aspect
public class TimeAspect {

    @Around("execution(* study.aop.order..*(..))")
    public void measure(ProceedingJoinPoint pjp) throws Throwable {
        System.out.format("[시작] %s%n", pjp.getSignature());
        long start = System.currentTimeMillis();
        pjp.proceed();
        System.out.format("[종료] %s %dms%n", pjp.getSignature(), System.currentTimeMillis() - start);
    }
}
```

컴파일도 되고 테스트도 통과한다. 그런데 `[시작]` 이 한 줄도 찍히지 않는다.

```
주입된 객체 = class study.aop.order.OrderService
주문 완료: book
```

단서는 첫 줄이다. 주입된 객체가 그냥 `OrderService` 다. Aspect가 적용되면 여기에 **프록시**가 들어와야 한다.

원인은 import 문에 있다.

```java
import org.aspectj.lang.annotation.Aspect;          // AspectJ 라이브러리
import org.springframework.stereotype.Component;    // Spring
```

`@Aspect` 는 Spring이 아니라 **AspectJ** 의 어노테이션이다. Spring은 AspectJ의 문법만 빌려 쓴다. `@Aspect` 는 "이 클래스에 Advice가 있다"는 표시일 뿐, **빈으로 등록하지 않는다.** Spring은 자기가 관리하는 빈 중에서만 Aspect를 찾는다. 그래서 `@Component` 가 없으면 에러 없이 무시된다.

```java
@Aspect
@Component      // ← 빈으로 등록해야 Spring이 찾는다
public class TimeAspect { ... }
```

### 문제 2: 반환값이 `null` 이 된다

`@Component` 를 붙이자 Aspect가 동작했다. 그런데 결과가 이상하다.

```
주입된 객체 = class study.aop.order.OrderService$$SpringCGLIB$$0
[시작] String study.aop.order.OrderService.order(String)
[종료] String study.aop.order.OrderService.order(String) 105 ms
null
```

클래스 이름이 `OrderService$$SpringCGLIB$$0` 으로 바뀌었다. 이게 프록시다. 그런데 `주문 완료: book` 이 아니라 `null` 이 나온다.

```
테스트 ──order("book")──▶ 프록시 ──▶ measure() ──proceed()──▶ 진짜 order()
                                                               │
   ◀──── null ◀──── 반환할 것이 없음(void) ◀── "주문 완료: book" ┘
                                       ↑ 여기서 버려진다
```

프록시는 **Advice 메서드가 반환한 값**을 호출한 쪽에 돌려준다. `void` 로 선언했으니 돌려줄 게 없다. 주문은 처리됐는데 결과가 사라진다. 이것도 에러가 나지 않는다.

`proceed()` 의 결과를 받아서 반환해야 한다. 반환 타입은 `Object` 다. 이 Aspect는 `String` 을 반환하는 메서드에도, `int` 를 반환하는 메서드에도 적용될 수 있기 때문이다.

### 문제 3: 예외가 나면 종료 로그가 없다

`order("bad")` 를 호출하면 `[시작]` 만 찍힌다. `proceed()` 에서 예외가 나면 그 아래 줄은 실행되지 않기 때문이다.

여기서 `catch` 로 예외를 잡으면 안 된다. 잡으면 호출한 쪽이 예외를 받지 못한다. Aspect는 기록만 하고 예외는 그대로 지나가게 해야 한다. 답은 **`catch` 없는 `try-finally`** 다.

```java
@Aspect
@Component
public class TimeAspect {

    @Around("execution(* study.aop.order..*(..))")
    public Object measure(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            System.out.format("[시작] %s%n", pjp.getSignature());
            return pjp.proceed();
        } finally {
            System.out.format("[종료] %s %dms%n", pjp.getSignature(), System.currentTimeMillis() - start);
        }
    }
}
```

"catch가 없으면 throw를 해야 하는 거 아닌가?" 하는 의문이 들 수 있다. 그렇지 않다.

| 키워드 | 위치 | 뜻 |
|---|---|---|
| `throw e` | 메서드 안 | 지금 이 예외를 던진다 |
| `throws Throwable` | 메서드 선언부 | 이 메서드에서 예외가 밖으로 나갈 수 있다고 알린다 |

잡지 않은 예외는 **자동으로** 호출한 쪽에 전달된다. `finally` 는 정상 반환이든 예외든 메서드를 나가기 전에 항상 실행된다. 그래서 두 경우 모두 `[종료]` 가 찍히고, 반환값과 예외도 그대로 전달된다.

### 정리: `@Around` 작성 규칙

| 규칙 | 어기면 |
|---|---|
| `@Aspect` 와 **`@Component`** 를 함께 붙인다 | Aspect가 조용히 무시된다 |
| 반환 타입은 **`Object`**, `proceed()` 결과를 **반환**한다 | 호출한 쪽이 `null` 을 받는다 |
| 종료 처리는 **`finally`** 에 둔다 | 예외가 나면 실행되지 않는다 |
| **`catch` 로 예외를 삼키지 않는다** | 호출한 쪽이 예외를 받지 못한다 |

**넷 다 에러 없이 조용히 틀린다.** 그래서 테스트는 눈으로 보는 `println` 대신 검증으로 쓰는 게 좋다.

```java
@Test
void 정상_주문() {
    assertThat(AopUtils.isAopProxy(orderService)).isTrue();              // 빈 등록 누락을 잡는다
    assertThat(orderService.order("book")).isEqualTo("주문 완료: book");  // null 반환을 잡는다
}
```

---

## 동작 원리: 프록시와 CGLIB

### 호출 흐름

Spring은 진짜 객체 대신 **프록시를 빈으로 등록**한다. 다른 빈은 프록시를 주입받는다.

```
호출하는 쪽 ──order("book")──▶ [ 프록시 ] ──proceed()──▶ [ 진짜 OrderService ]
                                 │  ▲
                                 │  └ Advice 의 "뒤" 코드
                                 └ Advice 의 "앞" 코드
```

호출하는 쪽은 프록시를 받았다는 걸 모른다. 타입이 `OrderService` 와 같기 때문이다.

### CGLIB: 상속 + 오버라이드

`$$SpringCGLIB$$0` 의 CGLIB는 **실행 중에 대상 클래스를 상속한 클래스를 만드는** 라이브러리다. Spring Boot는 기본으로 CGLIB를 쓴다(`spring.aop.proxy-target-class=true`).

Spring이 만드는 클래스는 개념상 이런 모양이다.

```java
class OrderService$$SpringCGLIB$$0 extends OrderService {

    private final OrderService target;          // 진짜 객체
    private final List<Advice> advices;         // 적용할 Advice 목록

    @Override
    public String order(String item) {
        // 1. Advice 실행 (시작 시간 기록)
        // 2. target.order(item)  ← 진짜 객체에 위임
        // 3. Advice 실행 (걸린 시간 출력)
    }
}
```

이 구조에서 3가지 사실이 나온다. **뒤에 나오는 함정은 전부 이 3가지에서 생긴다.**

| 사실 | 결과 |
|---|---|
| ① 프록시는 **오버라이드**로 끼어든다 | 오버라이드할 수 없는 메서드(`final`, `private`)에는 Advice가 없다 |
| ② 프록시는 진짜 객체에 **위임**한다 | 진짜 객체 안의 `this` 는 프록시가 아니라 진짜 객체다 |
| ③ 프록시와 진짜 객체는 **별개 객체**다 | 프록시의 필드는 주입되지 않는다. 전부 `null` 이다 |

③의 이유: Spring은 Objenesis로 프록시 객체를 만든다. Objenesis는 생성자를 호출하지 않고 객체를 만든다. 그래서 프록시의 필드는 초기화되지 않는다.

### JDK 동적 프록시와 비교

| | JDK 동적 프록시 | CGLIB |
|---|---|---|
| 방식 | **인터페이스**를 구현한 프록시 | **클래스**를 상속한 프록시 |
| 조건 | 대상이 인터페이스를 구현해야 함 | 대상 클래스가 `final` 이 아니어야 함 |
| 주입 타입 | 인터페이스 타입으로만 가능 | 구체 클래스 타입으로도 가능 |
| Spring Boot 기본 | ❌ | ⭕ |

### 프록시가 만들어지는 시점

```
1. 컴포넌트 스캔: @Component, @Service … 가 붙은 클래스를 빈으로 만든다
2. 빈 후처리기(BeanPostProcessor)가 빈 중에서 @Aspect 가 붙은 것을 고른다   ← 빈이 아니면 후보도 못 된다
3. 다른 빈마다 Pointcut 에 맞는 메서드가 있는지 검사한다
4. 맞으면 진짜 객체 대신 프록시를 컨테이너에 넣는다
```

빈 후처리기는 빈을 만든 직후에 그 빈을 검사하거나 다른 객체로 바꿔치기하는 장치다. 문제 1에서 `@Component` 가 필요했던 이유가 2번 단계다. `@Transactional`, `@Cacheable`, `@Async` 도 같은 과정으로 프록시가 된다.

---

## 프록시가 가로채지 못하는 호출

공통 질문은 하나다. **"프록시가 그 호출을 가로챌 수 있는가?"**

| 원인 | 이유 | 증상 |
|---|---|---|
| **내부 호출** (`this.method()`) | ② `this` 는 진짜 객체 | **조용히 무시** |
| `final` 메서드 | ① 오버라이드 불가 | **조용히 무시 + NPE 가능** (③) |
| `private` 메서드 | ① 오버라이드 불가. 항상 내부 호출 | 조용히 무시 |
| `final` 클래스 | ① 상속 불가 | 앱 시작 시 에러 |
| `new` 로 직접 만든 객체 | 빈이 아니라 프록시가 없음 | 조용히 무시 |
| 생성자·`@PostConstruct` 에서 호출 | ② 내부 호출. 프록시가 아직 없을 수도 있음 | 조용히 무시 |

### 내부 호출: 실제로 돌려 보기

```java
public String orderTwice(String item) {
    return order(item) + " / " + order(item);   // 사실은 this.order()
}
```

Aspect가 `order` 패키지의 모든 메서드에 적용되니, `orderTwice` 1번 + `order` 2번으로 3쌍이 중첩돼서 찍힐 것 같다. 실제 결과는 이렇다.

```
[시작] String study.aop.order.OrderService.orderTwice(String)
[종료] String study.aop.order.OrderService.orderTwice(String) 206 ms
주문 완료: book / 주문 완료: book
```

**1쌍뿐이다.** `order()` 는 분명 2번 실행됐다(206ms = 100ms × 2). 그런데 Advice는 한 번도 감싸지 않았다.

```
테스트 ──orderTwice()──▶ [ 프록시 ] ──▶ [ 진짜 객체 ].orderTwice()
                          Advice 실행           │ this.order()   ← this = 진짜 객체
                                                ▼
                                         [ 진짜 객체 ].order()   ← 프록시를 안 거침
```

프록시는 객체 바깥에 있는 문이다. 객체 안에서 일어나는 호출은 그 문을 지나지 않는다.

### `final` 메서드의 NPE

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;

    public final void cancel(Long id) {         // final → 오버라이드되지 않음
        orderRepository.deleteById(id);         // 프록시 객체 자신의 메서드가 실행됨
    }                                           // 프록시의 orderRepository 는 null → NPE
}
```

"Advice가 안 걸린다"가 아니라 **"갑자기 NPE가 난다"**로 나타난다. 원인을 찾기 가장 어려운 경우다.

### 내부 호출 해결 방법

| 방법 | 내용 | 추천 |
|---|---|---|
| **클래스를 나눈다** | 메서드를 다른 빈으로 옮기고 주입받아 호출한다 | ⭐ 기본 |
| 자기 자신 주입 | `@Lazy @Autowired OrderService self;` 후 `self.order()` | 급할 때만 |
| `AopContext.currentProxy()` | 현재 프록시를 꺼내 호출. `exposeProxy` 설정 필요 | 비추천 |
| AspectJ 위빙 | 바이트코드에 직접 Advice를 넣는다. 내부 호출도 잡는다 | 특수한 경우 |

"내부 호출에 다른 부가 기능이 필요하다"는 건 보통 **그 메서드가 다른 책임을 가진다**는 신호다. 그래서 클래스를 나누는 게 기본이고, 설계도 같이 좋아진다.

---

## `@Transactional` 함정 사례

### `@Transactional` 도 `@Around` Advice다

Spring의 `TransactionInterceptor` 는 개념상 앞에서 만든 `TimeAspect` 와 같은 모양이다.

```java
public Object invoke(MethodInvocation invocation) throws Throwable {
    TransactionStatus tx = transactionManager.getTransaction(definition);  // 시작
    Object result;
    try {
        result = invocation.proceed();                                    // 진짜 메서드
    } catch (Throwable ex) {
        rollbackIfNeeded(tx, ex);                                         // 규칙에 맞으면 롤백
        throw ex;                                                         // 예외는 그대로 전달
    }
    transactionManager.commit(tx);                                        // 커밋
    return result;
}
```

그래서 **앞의 함정이 전부 `@Transactional` 에도 적용된다.**

또 하나 알아야 할 사실이 있다. 트랜잭션은 한 번 시작하면 **같은 스레드의 모든 호출에 이어진다.** DB 연결이 스레드에 묶여 있기 때문이다.

### 기본 규칙: 어노테이션은 입구에 붙인다

**입구**는 다른 빈(예: Controller)이 호출하는 public 메서드다.

```java
@Service
public class OrderService {

    @Transactional                        // 입구. 여기서 트랜잭션 시작
    public void placeOrder(OrderRequest req) {
        Order order = createOrder(req);   // this 호출. 이미 트랜잭션 안 → 문제없음
        decreaseStock(req);
        pay(order);
    }                                     // 커밋 (예외면 롤백)

    private Order createOrder(...) { ... }    // 어노테이션 필요 없음
    private void decreaseStock(...) { ... }
    private void pay(...) { ... }
}
```

**메서드를 나누는 건 자유다.** 내부 호출이 문제가 되는 건 **안쪽 메서드에 입구와 다른 설정이 필요할 때**뿐이다. 아래 사례들이 그 경우다.

### 사례 1: 입구에 트랜잭션이 없고 안쪽에만 있다

**❌ 문제**

```java
@Service
@RequiredArgsConstructor
public class MemberService {

    public void join(JoinRequest req) {            // 입구. 트랜잭션 없음
        validateDuplicate(req.email());
        save(req);                                 // this.save() → 프록시 안 거침
    }

    @Transactional                                 // ← 적용 안 됨
    public void save(JoinRequest req) {
        memberRepository.save(req.toMember());     // 각자 짧은 트랜잭션으로 즉시 커밋
        pointRepository.save(Point.welcome());     // 예외 → 회원만 남고 포인트는 없음
    }
}
```

두 저장이 한 트랜잭션으로 묶이지 않는다. Spring Data JPA의 `save()` 는 각자 짧은 트랜잭션으로 바로 커밋된다.

**⭕ 해결 A: 입구에 붙인다 (기본)**

```java
@Transactional
public void join(JoinRequest req) {
    validateDuplicate(req.email());
    save(req);                                    // 같은 트랜잭션
}

private void save(JoinRequest req) { ... }        // private 도우미
```

**⭕ 해결 B: 입구에 느린 외부 호출이 있으면 DB 작업만 다른 빈으로**

트랜잭션 동안 DB 연결을 붙잡는다. 외부 API가 2초 걸리면 연결도 2초 동안 묶인다. 요청이 몰리면 **커넥션 풀이 바닥나서 다른 요청까지 멈춘다.**

```java
@Service
@RequiredArgsConstructor
public class MemberService {
    private final EmailVerifyClient emailVerifyClient;
    private final MemberWriter memberWriter;

    public void join(JoinRequest req) {            // 트랜잭션 없음
        emailVerifyClient.verify(req.email());     // 느린 호출은 트랜잭션 밖
        memberWriter.save(req);                    // 다른 빈 → 트랜잭션 적용
    }
}

@Component
@RequiredArgsConstructor
public class MemberWriter {
    @Transactional                                 // DB 작업만 짧게 묶는다
    public void save(JoinRequest req) {
        memberRepository.save(req.toMember());
        pointRepository.save(Point.welcome());
    }
}
```

### 사례 2: 안쪽에 별도 트랜잭션(`REQUIRES_NEW`)이 필요하다

요구사항: 결제가 실패하면 주문은 롤백한다. 그래도 **실패 기록은 남긴다.**

**❌ 문제**

```java
@Transactional
public void placeOrder(OrderRequest req) {
    orderRepository.save(req.toOrder());
    try {
        paymentClient.pay(req);
    } catch (PaymentException e) {
        saveFailureLog(req, e);                  // this 호출 → REQUIRES_NEW 무시
        throw e;                                 // 주문 롤백 → 실패 기록도 함께 롤백
    }
}

@Transactional(propagation = Propagation.REQUIRES_NEW)   // ← 적용 안 됨
public void saveFailureLog(OrderRequest req, Exception e) { ... }
```

실패 기록이 필요한 때가 바로 실패한 때다. 그런데 그때 **항상** 사라진다.

**⭕ 해결: 다른 빈으로 분리**

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final FailureLogService failureLogService;

    @Transactional
    public void placeOrder(OrderRequest req) {
        orderRepository.save(req.toOrder());
        try {
            paymentClient.pay(req);
        } catch (PaymentException e) {
            failureLogService.save(req, e);      // 다른 빈 → 새 트랜잭션에서 즉시 커밋
            throw e;                             // 주문만 롤백
        }
    }
}

@Service
public class FailureLogService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void save(OrderRequest req, Exception e) {
        failureLogRepository.save(FailureLog.of(req, e));
    }
}
```

### 사례 3: 클래스는 `readOnly`, 쓰기 메서드만 `@Transactional`

**❌ 문제**

```java
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
public class PostService {

    public PostDto getPost(Long id) {             // 입구. readOnly
        Post post = postRepository.findById(id).orElseThrow();
        increaseViewCount(post);                  // this 호출 → readOnly 그대로
        return PostDto.from(post);
    }

    @Transactional                                // ← 적용 안 됨
    public void increaseViewCount(Post post) {
        post.increaseViewCount();                 // 변경 감지로 UPDATE 를 기대
    }
}
```

`readOnly = true` 면 Hibernate가 변경 감지(dirty checking) 결과를 DB에 flush 하지 않는다. 조회수가 **에러 없이 영원히 그대로**다.

**❌ 빈만 분리해도 해결되지 않는다**

여기가 이 글에서 가장 헷갈리는 부분이다.

```java
@Service
public class ViewCountService {
    @Transactional                               // 기본 전파 = REQUIRED
    public void increase(Post post) {
        post.increaseViewCount();                // 여전히 반영 안 됨
    }
}
```

이번에는 프록시를 거친다. 그런데 기본 전파 속성 `REQUIRED` 는 **이미 트랜잭션이 있으면 거기에 참여한다.** 바깥의 readOnly 트랜잭션에 참여하므로 안쪽 설정은 무시된다. 사례 3의 원인은 내부 호출만이 아니라 **입구의 속성이 실제 동작과 맞지 않는 것**이다.

**⭕ 해결 A: 입구 속성을 실제 동작에 맞춘다 (기본)**

```java
@Transactional                                    // 이 입구는 쓰기를 한다
public PostDto getPost(Long id) {
    Post post = postRepository.findById(id).orElseThrow();
    post.increaseViewCount();
    return PostDto.from(post);
}
```

readOnly 여부는 **입구 메서드가 하는 일 전체**로 정한다. 안쪽에서 한 번이라도 쓰면 입구는 쓰기 트랜잭션이다.

**⭕ 해결 B: 쓰기만 별도 트랜잭션으로**

조회수 증가가 실패해도 조회는 성공해야 할 때 쓴다.

```java
@Service
@RequiredArgsConstructor
public class ViewCountService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void increase(Long postId) {           // 엔티티가 아니라 id 를 받는다
        postRepository.increaseViewCount(postId); // @Modifying UPDATE 쿼리
    }
}
```

**엔티티 대신 id를 넘긴다.** 새 트랜잭션은 영속성 컨텍스트가 다르다. 바깥에서 조회한 엔티티를 바꿔도 변경 감지가 동작하지 않는다.

### 사례 4: checked 예외는 롤백되지 않는다

프록시 문제는 아니지만, 같은 종류(조용히 틀림)라서 함께 적는다.

```java
public class PaymentException extends Exception { }      // checked 예외

@Transactional
public void placeOrder(OrderRequest req) throws PaymentException {
    orderRepository.save(req.toOrder());
    paymentClient.pay(req);                               // PaymentException 발생
}                                                         // ← 롤백 안 됨. 주문이 커밋된다
```

`@Transactional` 의 기본 규칙은 **`RuntimeException` 과 `Error` 만 롤백**이다. checked 예외는 커밋한다.

```java
// ⭕ 해결 A: 롤백 대상을 지정한다
@Transactional(rollbackFor = PaymentException.class)

// ⭕ 해결 B: 예외를 unchecked 로 만든다
public class PaymentException extends RuntimeException { }
```

### 사례 5: `@PostConstruct` 에서 호출

```java
@Service
public class CacheWarmer {
    @PostConstruct
    public void init() {
        loadAll();                     // this 호출. 프록시가 아직 없을 수도 있다
    }

    @Transactional(readOnly = true)    // ← 적용 안 됨
    public void loadAll() { ... }      // 지연 로딩 엔티티를 건드리면 LazyInitializationException
}
```

```java
// ⭕ 해결: 앱 준비가 끝난 뒤, 다른 빈에서 호출한다
@Component
@RequiredArgsConstructor
public class CacheWarmupRunner {
    private final CacheWarmer cacheWarmer;

    @EventListener(ApplicationReadyEvent.class)
    public void run() {
        cacheWarmer.loadAll();         // 프록시를 거친다
    }
}
```

### 같은 원리: `@Cacheable`, `@Async`

| 어노테이션 | 같은 클래스에서 내부 호출하면 | 해결 |
|---|---|---|
| `@Cacheable` | **캐시를 안 거친다.** 매번 DB 조회 | 다른 빈으로 분리 (예: `ProductQueryService`) |
| `@Async` | **동기로 실행된다.** 호출한 쪽이 기다린다 | 다른 빈으로 분리 (예: `NotificationSender`) |

### 사례 정리

| 사례 | 원인 | 해결 |
|---|---|---|
| 1. 입구에 트랜잭션 없음 | 내부 호출 | 입구에 붙인다. 느린 외부 호출이 있으면 DB 작업만 다른 빈으로 |
| 2. 안쪽에 `REQUIRES_NEW` 필요 | 내부 호출 | **다른 빈으로 분리** |
| 3. 클래스 `readOnly` + 안쪽 쓰기 | 내부 호출 + **`REQUIRED` 는 바깥에 참여** | 입구 속성을 맞춘다. 또는 `REQUIRES_NEW` + id 전달 |
| 4. checked 예외 | 기본 롤백 규칙 | `rollbackFor` 또는 unchecked 예외 |
| 5. `@PostConstruct` 호출 | 내부 호출 + 프록시 생성 전 | `ApplicationReadyEvent` + 다른 빈 |

> **트랜잭션의 성격은 입구가 정한다.** 안쪽 어노테이션은 "다른 빈 + `REQUIRES_NEW`"일 때만 입구와 다른 동작을 만든다.

---

## 서비스 클래스 구조: `readOnly` 를 어디에 두나

사례 3을 보면 "그럼 클래스에 `readOnly` 를 두는 게 맞나?"라는 질문이 생긴다. 흔히 쓰는 패턴은 두 가지다.

### 패턴 A: 같은 클래스 안에서 덮어쓰기

```java
@Service
@Transactional(readOnly = true)        // 기본: 읽기
public class PostService {
    public PostDto getPost(Long id) { ... }

    @Transactional                     // 쓰기: 메서드에서 덮어쓴다
    public Long create(PostCreateRequest req) { ... }
}
```

국내 강의와 예제에서 가장 많이 보는 형태다. 약점은 쓰기 메서드에 `@Transactional` 을 빼먹으면 readOnly로 실행된다는 것이다. **기본값이 쓰기에 안전하지 않은 쪽**이다.

### 패턴 B: 조회와 변경을 클래스로 나누기

```java
@Service
@Transactional(readOnly = true)
public class PostQueryService { ... }   // 전부 읽기

@Service
@Transactional
public class PostCommandService { ... } // 전부 쓰기
```

CQRS의 가벼운 형태다. 메서드에 붙일 게 없으니 빼먹을 것도 없다. 클래스 이름만 보고 트랜잭션 성격을 안다. 대신 클래스 수가 2배가 된다.

| 기준 | A: 같은 클래스 덮어쓰기 | B: Query / Command 분리 |
|---|---|---|
| 코드 양 | 적음 | 많음 |
| 어노테이션 누락 위험 | **있음 (조용히 틀림)** | 거의 없음 |
| 어울리는 규모 | 메서드 10개 안쪽, 단순 CRUD | 조회가 복잡하거나 커지는 도메인 |

구조만 보면 B가 더 깔끔하다. 실수할 여지를 구조로 없앴기 때문이다. 하지만 작은 CRUD까지 전부 B로 나누면 그것도 깔끔하지 않다. 그래서 이렇게 정하는 게 현실적이다.

1. A로 시작한다.
2. 서비스가 커지거나 조회가 복잡해지면 **그 도메인만** B로 나눈다.
3. 한 프로젝트 안에서는 기준을 하나로 정한다.

### `readOnly = true` 가 실제로 하는 일

| 효과 | 내용 |
|---|---|
| Hibernate 최적화 | 변경 감지용 스냅샷을 만들지 않고 flush 하지 않는다 |
| 의도 표시 | "이 메서드는 쓰지 않는다"를 코드로 알린다 |
| 읽기 DB 분기 | 주/복제 DB 환경에서 복제 DB로 보낼 수 있다 (라우팅 설정 필요) |

작은 프로젝트에서는 성능 차이가 크지 않다. **의도 표시와 실수 방지**가 더 큰 이유다.

---

## 점검과 디버깅

### 프록시인지 확인

```java
System.out.println(orderService.getClass());             // ...$$SpringCGLIB$$0 이면 프록시
assertThat(AopUtils.isAopProxy(orderService)).isTrue();
```

### 지금 트랜잭션 안인지 확인

```java
boolean active   = TransactionSynchronizationManager.isActualTransactionActive();
boolean readOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
```

의심되는 메서드 첫 줄에 잠깐 넣고 출력해 본다.

### 트랜잭션 로그 보기

```properties
logging.level.org.springframework.transaction.interceptor=TRACE
logging.level.org.springframework.orm.jpa.JpaTransactionManager=DEBUG
```

`Getting transaction for [...]` 로그가 **어느 메서드 이름으로** 찍히는지 본다. 기대한 메서드 이름이 없으면 프록시를 거치지 않은 것이다.

### 코드 리뷰 체크리스트

- [ ] `@Transactional(propagation = ...)`, `@Cacheable`, `@Async` 메서드를 같은 클래스에서 `this` 로 호출하는가?
- [ ] 어노테이션이 붙은 메서드가 `private` 이거나 `final` 인가?
- [ ] 쓰기를 하는 입구 메서드가 `readOnly` 트랜잭션으로 실행되는가?
- [ ] 롤백이 필요한 예외가 checked 예외인데 `rollbackFor` 가 없는가?
- [ ] 트랜잭션 안에서 느린 외부 API를 호출하는가?
- [ ] `@PostConstruct` 나 생성자에서 프록시 기능을 기대하는가?
- [ ] `@Aspect` 클래스에 `@Component` 가 있는가?
- [ ] `@Around` 가 `proceed()` 결과를 반환하는가? 예외를 삼키지 않는가?

---

## 마치며

이 글의 함정은 결국 한 문장으로 줄어든다. **Spring의 어노테이션 기능은 "프록시를 지나는 호출"에만 동작한다.**

- 프록시는 상속과 오버라이드로 끼어든다. 그래서 `final`, `private` 은 막힌다.
- 프록시는 진짜 객체에 위임한다. 그래서 `this` 호출은 프록시를 지나지 않는다.
- 트랜잭션은 입구에서 시작해 안쪽으로 이어진다. 그래서 속성은 입구가 정한다.

`@Transactional` 이 이상하게 동작할 때 "프록시가 이 호출을 가로챌 수 있는가?"부터 물어보면 대부분 답이 나온다.
