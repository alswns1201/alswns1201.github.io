---
title: "Kafka 설치와 Spring Boot 연동: EC2 설치부터 프로듀서·컨슈머까지"
date: 2025-12-14
categories: [Kafka]
redirect_from:
  - /posts/kafka-setup-ec2/
  - /posts/kafka-producer-consumer-spring-boot/
---

Kafka를 직접 설치해 보고, Spring Boot에 프로듀서·컨슈머를 붙이는 과정을 순서대로 정리한다.

1. AWS EC2 프리티어에 Kafka 설치하기, 그리고 이 구성이 왜 개발용일 수밖에 없는가
2. Kafka 프로듀서·컨슈머를 Spring Boot에 연동하기 — 기본 설정 다음에 봐야 할 것들

## AWS EC2 프리티어에 Kafka 설치하기, 그리고 이 구성이 왜 개발용일 수밖에 없는가

Kafka를 처음 접할 때 가장 좋은 방법은 로컬이 아니라 실제 서버에 직접 설치해보는
것이다. 다만 AWS 프리티어(t3.micro, 메모리 1GB) 위에 올리다 보면 튜토리얼에는 잘
안 나오는 제약들과 바로 부딪힌다 — 그리고 그 제약들이 오히려 Kafka가 프로덕션에서
왜 그렇게 무겁게 취급되는지를 이해하는 데 도움이 된다.

### 설치 자체는 단순하다

```bash
sudo apt update
sudo apt install openjdk-17-jdk   # Kafka 4.x는 JDK 17 이상 요구

wget https://dlcdn.apache.org/kafka/4.0.0/kafka_2.13-4.0.0.tgz
tar -xzf kafka_2.13-4.0.0.tgz
```

### 문제 1: 메모리 1GB로는 기본 힙 설정조차 버겁다

Kafka는 기본 힙 크기를 넉넉하게 잡도록 설계되어 있다 — 프로덕션에서는 보통 6GB
이상을 권장한다. t3.micro의 1GB 메모리로는 어림도 없어서, 강제로 낮춰야 한다.

```bash
export KAFKA_HEAP_OPTS="-Xmx400m -Xms400m"
```

이렇게 줄여도 OS와 JVM 자체 오버헤드까지 감안하면 여유가 거의 없다. 그래서 스왑을
추가로 설정해 디스크를 메모리처럼 쓰게 만든다.

```bash
sudo dd if=/dev/zero of=/swapfile bs=128M count=16
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

**여기서 중요한 건 이게 정상적인 해법이 아니라 "학습용 임시방편"이라는 점을 아는
것이다.** 스왑은 디스크 I/O이므로 메모리 접근보다 자릿수가 다르게 느리다. Kafka처럼
지연시간에 민감한 로그 기반 시스템에서 스왑이 활성화된다는 건 사실상 브로커가
성능 저하 상태로 들어간다는 뜻이다. 실습 환경에서는 "일단 켜지게" 만드는 용도로
쓰지만, 프로덕션에서 스왑에 의존한다는 건 인스턴스 스펙 자체가 부족하다는 신호로
봐야 한다.

### 문제 2: advertised.listeners — 클라우드에서 가장 많이 걸려 넘어지는 설정

```bash
vi config/server.properties
```

기본값의 `advertised.listeners`는 `localhost`를 가리킨다. 이대로 두면 브로커
자신은 잘 뜨지만, **외부에서 접속한 클라이언트가 브로커로부터 돌려받는 메타데이터에
"나에게 연결하려면 localhost로 오라"는 잘못된 주소가 담긴다.** Kafka 클라이언트는
먼저 아무 브로커에 접속해서 "이 토픽 담당은 어느 브로커냐"는 메타데이터를 받은 뒤,
그 응답에 적힌 주소로 실제 연결을 다시 맺는 방식으로 동작하기 때문이다. 그래서
`advertised.listeners`를 EC2의 퍼블릭 IP로 바꿔주지 않으면, 최초 연결은 되는데
그 다음 실제 프로듀스/컨슘 요청이 알 수 없는 이유로 계속 실패하는 상황을 겪게 된다 —
클라우드에서 Kafka를 처음 붙일 때 가장 흔한 삽질 포인트다.

### 문제 3: 이 구성은 근본적으로 이중화가 안 된다

```bash
export KAFKA_CLUSTER_ID=$(bin/kafka-storage.sh random-uuid)
bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties
bin/kafka-server-start.sh -daemon config/server.properties
```

`--standalone` 플래그가 이 실습의 본질을 보여준다 — 브로커가 딱 하나다. 브로커가
하나뿐이면 토픽의 복제 계수(replication factor)는 물리적으로 1일 수밖에 없고,
이 인스턴스가 죽으면 데이터는 그대로 사라진다. 프로덕션 Kafka 클러스터가 최소
3개 브로커로 구성되고 복제 계수 3을 기본값처럼 쓰는 이유가 바로 이 지점이다 —
브로커 한 대가 죽어도 나머지 두 대가 데이터를 들고 있어야 서비스가 안 끊긴다.
프리티어 한 대짜리 구성은 Kafka의 API와 운영 감각을 익히기엔 좋지만, "왜 Kafka
클러스터를 최소 3대로 구성하라고 하는지"는 이 구성만으로는 체감하기 어렵다 —
그 답은 정확히 이 실습에서 생략된 부분(다중 브로커 + 복제)에 있다.

### 정리

- 힙을 줄이고 스왑을 켜는 건 프리티어에서 Kafka를 "돌아가게" 만드는 임시방편이지,
  본받을 설정이 아니다.
- `advertised.listeners`를 실제 접근 가능한 주소로 맞추지 않으면 최초 연결 이후
  실제 데이터 송수신이 막힌다 — 클라우드 환경에서 Kafka 연결 문제의 상당수가
  여기서 시작된다.
- 단일 브로커 구성은 복제 계수 1을 강제한다는 뜻이고, 이는 곧 무장애 요구사항과
  양립할 수 없다 — 이 한계를 인지하고 학습용으로만 쓰는 게 중요하다.

---

## Kafka 프로듀서·컨슈머를 Spring Boot에 연동하기 — 기본 설정 다음에 봐야 할 것들

Kafka에 메시지를 넣고 받는 것 자체는 몇 줄이면 끝난다. 진짜 판단이 필요한 지점은
"이걸 프로덕션에서 그대로 써도 되는가"다. 이메일 발송 이벤트를 예로 프로듀서와
컨슈머를 각각 붙여보고, 최소 설정 그대로 운영에 올리면 왜 위험한지를 정리한다.

### 프로듀서: 최소 설정

```groovy
implementation 'org.springframework.kafka:spring-kafka'
implementation 'com.fasterxml.jackson.core:jackson-databind'
```

```properties
spring.kafka.bootstrap-servers=[브로커 주소]
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer
```

```java
@Service
@RequiredArgsConstructor
public class EmailService {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public void sendEmail(SendEmailRequestDto dto) {
        EmailSendMessage message = new EmailSendMessage(dto.from(), dto.to(), dto.subject(), dto.body());
        this.kafkaTemplate.send("email.send", toJsonString(message));
    }

    private String toJsonString(Object o) {
        ObjectMapper objectMapper = new ObjectMapper();
        try {
            return objectMapper.writeValueAsString(o);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Json 직렬화 실패");
        }
    }
}
```

이 코드는 동작은 한다. 하지만 프로덕션 기준으로 보면 세 가지가 걸린다.

#### 1) 메시지에 키가 없다 — 순서 보장을 포기한 것과 같다

`kafkaTemplate.send("email.send", jsonString)`처럼 키 없이 보내면, 파티셔너가
라운드로빈으로(또는 배치 단위로) 파티션을 정한다. Kafka는 **파티션 내부**에서만
순서를 보장하므로, 키가 없으면 같은 수신자에게 가는 이메일 이벤트들이 서로 다른
파티션에 흩어질 수 있고, 그러면 어떤 순서로 처리될지 보장할 수 없다. "이 유저의
이벤트는 발생한 순서대로 처리돼야 한다"는 요구사항이 조금이라도 있다면, 그 유저를
식별하는 값(수신자 이메일, 유저 ID 등)을 키로 넣어야 한다 — 같은 키는 항상 같은
파티션으로 가는 게 Kafka 파티셔닝의 기본 규칙이기 때문이다.

```java
kafkaTemplate.send("email.send", dto.to(), toJsonString(message));
```

#### 2) `ObjectMapper`를 매 호출마다 새로 만든다

`ObjectMapper`는 생성 비용이 작지 않고, 무엇보다 **스레드 세이프해서 재사용하도록
설계된 객체**다. 요청마다 `new ObjectMapper()`를 하는 건 불필요한 객체 생성 비용을
매번 지불하는 것과 같다. Bean으로 등록해서 재사용하거나, 아예 `JsonSerializer`를
Kafka 프로듀서 설정에 등록해서 직렬화를 프레임워크에 맡기는 편이 낫다.

```properties
spring.kafka.producer.value-serializer=org.springframework.kafka.support.serializer.JsonSerializer
```

이러면 서비스 코드에서 `toJsonString()` 같은 수동 직렬화 로직 자체가 사라진다.

#### 3) 전송 실패를 무시하고 있다

`kafkaTemplate.send(...)`는 비동기로 동작하고 `CompletableFuture`를 반환한다. 반환값을
그냥 버리면, 브로커가 일시적으로 응답이 없거나 전송이 실패해도 애플리케이션은 그 사실을
전혀 모른다 — 로그도 안 남고 예외도 안 던져진다. 최소한 콜백을 붙여서 실패를 로깅하거나,
`acks` 설정(`acks=all`이면 모든 ISR 복제본의 ack을 받을 때까지 기다린다)을 명시적으로
정해야 "메시지가 실제로 안전하게 저장됐는가"에 대한 신뢰 수준을 스스로 알 수 있다.

```java
kafkaTemplate.send("email.send", dto.to(), toJsonString(message))
    .whenComplete((result, ex) -> {
        if (ex != null) {
            log.error("이메일 이벤트 전송 실패: to={}", dto.to(), ex);
        }
    });
```

프로듀서 연동 자체는 몇 분이면 끝나지만, "이 메시지들이 순서대로 처리돼야 하는가",
"전송 실패를 감지할 방법이 있는가", "직렬화 객체를 매번 새로 만들고 있지 않은가" —
이 세 가지를 확인하지 않은 최소 설정은 프로토타입 단계에서만 안전하다.

### 컨슈머: 발행된 이벤트 소비하기

같은 `email.send` 토픽을 소비하는 컨슈머 차례다.

#### 설정값이 뜻하는 것

```properties
server.port=0
spring.kafka.bootstrap-servers=[AWS EC2 서버 IP:PORT]
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.auto-offset-reset=earliest
```

각 옵션은 그냥 붙여넣을 값이 아니라 실제로 동작을 좌우한다.

- `auto-offset-reset=earliest`: 컨슈머 그룹이 커밋해둔 오프셋이 없을 때(처음 붙거나,
  커밋 기록이 만료됐을 때) 토픽의 맨 처음부터 읽을지(`earliest`), 지금 시점 이후 것만
  읽을지(`latest`)를 결정한다. 로컬 테스트에서는 지금까지 쌓인 메시지를 다 보고 싶으니
  `earliest`가 편하지만, 운영에서 신규 컨슈머 그룹을 `earliest`로 붙이면 과거 데이터를
  전부 재처리하게 되어 부작용(중복 이메일 발송 같은)이 생길 수 있다.
- `key/value-deserializer`: Kafka는 메시지를 바이트 배열로만 다룬다. 역직렬화기는
  "이 바이트를 어떻게 객체로 되돌릴지"를 정하는 계층이고, 프로듀서 쪽 직렬화기와
  반드시 짝이 맞아야 한다 — 여기서는 문자열로 보내고 문자열로 받은 뒤 애플리케이션
  코드(`EmailSendMessage.fromJson`)에서 JSON 파싱을 한 번 더 하는 구조다.

#### `@KafkaListener`

```java
@Slf4j
@Service
public class EmailSendConsumer {

    @KafkaListener(topics = "email.send", groupId = "email-send-group")
    public void consumer(String message) {
        log.info("kafka message {} ", message);
        EmailSendMessage emailSendMessage = EmailSendMessage.fromJson(message);
        log.info("success");
    }
}
```

`groupId`가 컨슈머 그룹을 결정한다. 같은 `groupId`를 가진 인스턴스가 여러 개면 Kafka는
토픽의 파티션을 그 인스턴스들에게 나눠준다 — 즉 컨슈머를 늘리는 것만으로 처리량을
수평 확장할 수 있다(단, 파티션 수가 상한이다. 파티션이 3개면 4번째 인스턴스는 놀게 된다).

#### 이 구성이 프로덕션에서는 왜 위험한가

이 코드는 로컬 실습용으로는 충분하지만, 그대로 운영에 올리면 문제가 생긴다.

**1) 커밋 시점을 알고 써야 한다**

순수 Kafka 클라이언트는 `enable.auto.commit=true`가 기본이라 처리 여부와 상관없이 주기적으로 오프셋을 커밋한다.
Spring Kafka는 이걸 **기본으로 끄고**, 리스너 메서드가 정상적으로 끝난 뒤 컨테이너가 커밋한다(`AckMode.BATCH`).
그래서 "처리 전에 커밋돼서 유실"되는 일은 기본 설정에서는 잘 생기지 않는다.
다만 리스너 안에서 작업을 **별도 스레드로 넘기고 바로 리턴**하면, 실제 처리가 끝나기 전에 커밋된다.
처리 완료 시점을 직접 정해야 한다면 `AckMode.MANUAL`로 두고 성공했을 때 `Acknowledgment.acknowledge()`를 호출한다.

**2) 실패했을 때 기본 동작을 바꿔야 한다**

리스너가 예외를 던지면 Spring Kafka의 기본 `DefaultErrorHandler`가 같은 메시지를 **짧은 간격으로 몇 번(기본 9번) 재시도한 뒤,
로그만 남기고 건너뛴다.** 즉 기본값으로는 결국 그 메시지가 사라진다. 또 메시지 형식이 깨진 경우(영구 오류)도 똑같이
재시도하느라 그 파티션이 잠깐 멈춘다.
그래서 보통은 재시도 간격·횟수를 정하고, 형식 오류 같은 예외는 재시도하지 않도록 지정하고,
끝내 실패한 메시지는 `DeadLetterPublishingRecoverer`로 DLQ 토픽에 보낸다.

```java
@Bean
DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    DefaultErrorHandler handler = new DefaultErrorHandler(
            new DeadLetterPublishingRecoverer(template),          // 실패 → email.send.DLT
            new ExponentialBackOff(1_000L, 2.0));                 // 1초, 2초, 4초 ...
    handler.addNotRetryableExceptions(JsonProcessingException.class);   // 형식 오류는 바로 DLQ
    return handler;
}
```

재시도를 어디서, 언제까지 할지는 [큐 컨슈머는 재시도를 언제까지 해야 할까](/posts/queue-consumer-retry-limits/)에서 더 자세히 다뤘다.

**3) 멱등성(idempotency) 문제**

Kafka의 기본 전달 보장은 "적어도 한 번(at-least-once)"이다 — 즉 같은 메시지가
두 번 이상 도착할 수 있다(컨슈머가 처리 후 커밋 직전에 죽는 경우 등). 이메일
발송처럼 부작용이 있는 처리를 하는 컨슈머라면, 메시지 자체에 멱등키를 두고
"이미 처리한 메시지인지" 확인하는 로직이 없으면 중복 발송이 실제로 일어난다.

### 정리

프로듀서-컨슈머 구성은 Kafka의 기본 흐름을 이해하기엔 충분하지만, 그대로
프로덕션에 올리기 전에 확인해야 할 게 각각 세 가지씩 있다.

- **프로듀서**: 메시지 키로 순서를 보장하는가, 직렬화 객체를 재사용하는가, 전송
  실패를 감지하는가.
- **컨슈머**: 커밋이 실제 처리 완료 뒤에 일어나는가, 기본 에러 핸들러(재시도 후 건너뛰기) 대신
  재시도/DLQ 전략이 있는가, 중복 처리에 대비한 멱등성이 있는가.

다음에 Kafka를 다시 만지게 되면 이 여섯 가지부터 채우고 시작할 것.
