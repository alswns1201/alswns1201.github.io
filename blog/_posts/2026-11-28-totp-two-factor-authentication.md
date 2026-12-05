---
title: "TOTP 2단계 인증은 어떻게 동작하나 — 등록부터 로그인 검증까지"
date: 2026-11-28 12:45:00 +0900
categories: [보안]
---
{% raw %}

관리자 페이지에 로그인할 때 비밀번호 다음에 Google Authenticator 같은 앱의 6자리 숫자를 입력하는 방식이 TOTP(Time-based One-Time Password)다.
신기한 점은 휴대폰이 **인터넷에 연결되어 있지 않아도** 서버와 같은 숫자를 만든다는 것이다. 서버가 숫자를 보내 주는 게 아니라, 양쪽이 **같은 비밀 값과 같은 시각**으로 각자 계산하기 때문이다.

이 글은 TOTP가 숫자를 만드는 원리, 등록(QR) 과정, 로그인 흐름에 붙이는 방법, 그리고 검증할 때 놓치기 쉬운 보안 포인트를 정리한다.

> 글에 나오는 계정·서비스 이름과 정책 값(시도 횟수 등)은 모두 예시다. 코드는 원리를 보여 주기 위한 예시 코드이고, RFC 6238 테스트 벡터로 결과를 확인했다.

## 왜 2단계인가

인증 요소는 세 종류로 나눈다. **아는 것**(비밀번호), **가진 것**(휴대폰, 보안 키), **나 자신**(지문, 얼굴).
비밀번호는 유출·재사용·추측에 약하다. 다른 종류의 요소를 하나 더 요구하면, 비밀번호가 새어 나가도 **휴대폰까지 가진 사람**이 아니면 로그인할 수 없다.

TOTP는 "가진 것"을 증명하는 방법이다. 등록할 때 휴대폰 앱에 비밀 값을 넣어 두고, 로그인할 때마다 그 비밀 값으로만 만들 수 있는 숫자를 요구한다.

## 원리: HOTP에서 TOTP로

### HOTP (RFC 4226): 카운터로 만드는 일회용 비밀번호

```
HOTP(K, C) = Truncate(HMAC-SHA1(K, C)) mod 10^6
```

- `K`: 서버와 앱이 나눠 가진 비밀 값(보통 20바이트)
- `C`: 카운터. 8바이트 정수
- HMAC-SHA1 결과 20바이트에서 4바이트를 골라(동적 절단) 정수로 만들고, 10^6으로 나눈 나머지를 6자리로 만든다.

카운터가 바뀔 때마다 완전히 다른 숫자가 나오고, `K`를 모르면 다음 숫자를 예측할 수 없다.
문제는 카운터를 양쪽이 맞춰야 한다는 점이다. 버튼을 눌러 숫자를 만들 때마다 카운터가 오르는데, 서버에 입력하지 않고 버튼만 누르면 서로 어긋난다.

### TOTP (RFC 6238): 카운터 대신 시각

```
C = floor((현재 유닉스 시각 − T0) / 30)      // T0 = 0, 30초 단위
TOTP = HOTP(K, C)
```

카운터를 **30초 단위로 자른 현재 시각**으로 바꾼 것이 전부다. 양쪽 시계만 대체로 맞으면 따로 맞출 게 없다. 그래서 휴대폰이 오프라인이어도 된다.

### 코드로 보기

```java
public final class Totp {
    private static final long PERIOD_SECONDS = 30;
    private static final int MODULO = 1_000_000;   // 6자리

    public static String generate(byte[] secret, long epochSeconds) {
        return hotp(secret, Math.floorDiv(epochSeconds, PERIOD_SECONDS));
    }

    static String hotp(byte[] secret, long counter) {
        byte[] message = ByteBuffer.allocate(8).putLong(counter).array();   // 8바이트 빅엔디언
        byte[] hash;
        try {
            Mac mac = Mac.getInstance("HmacSHA1");
            mac.init(new SecretKeySpec(secret, "HmacSHA1"));
            hash = mac.doFinal(message);                                     // 20바이트
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException(e);
        }
        // 동적 절단: 마지막 바이트의 하위 4비트를 시작 위치로 4바이트를 꺼낸다
        int offset = hash[hash.length - 1] & 0x0f;
        int binary = ((hash[offset] & 0x7f) << 24)      // 부호 비트 제거
                   | ((hash[offset + 1] & 0xff) << 16)
                   | ((hash[offset + 2] & 0xff) << 8)
                   |  (hash[offset + 3] & 0xff);
        return String.format("%06d", binary % MODULO);  // 앞자리 0 유지
    }
}
```

RFC 6238의 테스트 벡터(비밀 값 `"12345678901234567890"`)로 확인할 수 있다. 8자리 기준 결과의 뒤 6자리와 같아야 한다.

| 유닉스 시각 | RFC 결과 (8자리) | 위 코드 (6자리) |
|---|---|---|
| 59 | 94**287082** | 287082 |
| 1111111109 | 07**081804** | 081804 |
| 1234567890 | 89**005924** | 005924 |
| 20000000000 | 65**353130** | 353130 |

`%06d`를 빼먹으면 `081804`가 `81804`로 바뀌어 검증이 가끔 실패한다. 실서비스에서는 검증된 라이브러리를 쓰되, 원리는 이 정도면 전부다.

## 등록: 비밀 값을 휴대폰으로 옮기는 과정

TOTP의 보안은 **비밀 값을 서버와 사용자 휴대폰만 아는 것**에 달려 있다. 등록은 그 비밀 값을 안전하게 한 번 옮기는 과정이다.

```
1. 서버: 비밀 값 생성 (SecureRandom 20바이트) → "등록 대기" 상태로 저장
2. 서버: otpauth URI를 만들어 QR로 보여 줌
3. 사용자: 인증 앱으로 QR 스캔 → 앱이 비밀 값 저장, 6자리 표시 시작
4. 사용자: 앱에 보이는 6자리 입력
5. 서버: 검증 성공하면 "사용 중"으로 전환
```

QR에 들어가는 값은 이런 형식이다.

```
otpauth://totp/MyAdmin:alice@example.com?secret=JBSWY3DPEHPK3PXP&issuer=MyAdmin&algorithm=SHA1&digits=6&period=30
```

- `secret`은 비밀 값을 **Base32**로 인코딩한 것이다. (Java 표준 라이브러리에는 Base32가 없어 Apache Commons Codec 등을 쓴다.)
- `issuer`와 계정 이름은 앱 목록에 표시되는 이름이다.
- `algorithm`·`digits`·`period`를 바꿀 수는 있지만 **일부 인증 앱은 이 값을 무시하고 기본값(SHA1, 6자리, 30초)으로 계산한다.** 호환성을 위해 기본값을 쓰는 편이 안전하다.

**4~5단계(확인 입력)를 빼면 안 된다.** QR을 잘못 찍었거나 다른 앱에 등록됐는데 바로 "사용 중"으로 바꾸면, 사용자는 다음 로그인부터 영원히 맞는 숫자를 만들 수 없다.
첫 숫자를 맞혀야 등록이 끝나도록 해서 "이 사람이 비밀 값을 제대로 받았다"를 확인한다.

## 로그인 흐름에 붙이기

비밀번호와 OTP를 두 단계로 받을 때 핵심은 **1단계만 통과한 상태를 "로그인됨"으로 취급하지 않는 것**이다.

```
POST /login        (아이디 + 비밀번호)
  → 성공: "2단계 대기" 토큰 발급 (짧은 만료, OTP 검증 API에만 쓸 수 있음)
  → 첫 로그인이면 OTP 등록 단계로

POST /login/otp    ("2단계 대기" 토큰 + 6자리)
  → 성공: 그때 비로소 실제 세션/토큰 발급
```

- 1단계에서 실제 액세스 토큰을 주고 "화면에서 OTP를 입력하게" 하면, 화면을 건너뛰고 API를 바로 부르는 사람에게는 2단계가 없는 것과 같다.
- "2단계 대기" 토큰은 **어느 계정의 1단계를 통과했는지**를 담고, OTP API는 그 계정에 대해서만 검증한다. 요청 본문에 계정 ID를 따로 받으면 1단계를 다른 계정으로 통과하고 OTP는 남의 계정으로 시도하는 우회가 생긴다.
- 2단계 대기 토큰의 만료는 짧게(수 분) 둔다.

세션·토큰을 여러 서버에서 다루는 방식은 [서버가 여러 대일 때 로그인 세션 다루기](/posts/redis-session-multi-server/)에 정리했다.

## 검증할 때 놓치기 쉬운 것

### 1) 시계 오차: 앞뒤 한 칸까지

휴대폰 시계가 몇 초 틀리거나, 사용자가 숫자가 바뀌기 직전에 입력하면 서버의 현재 칸과 어긋난다. 그래서 보통 **현재 칸 ± 1칸**(앞뒤 30초)까지 맞으면 통과시킨다.
허용 범위를 넓힐수록 편하지만, 그만큼 유효한 숫자가 늘어나 추측 성공 확률도 커진다.

### 2) 재사용 막기

같은 30초 안에는 같은 숫자가 계속 유효하다. 어깨 너머로 본 숫자, 피싱 페이지가 가로챈 숫자를 **바로 다시 쓰는 것**을 막으려면, 마지막으로 통과한 칸 번호를 저장하고 그 이하의 칸은 거부한다.

```java
public static OptionalLong verify(byte[] secret, String code, long epochSeconds, long lastUsedStep) {
    long current = Math.floorDiv(epochSeconds, PERIOD_SECONDS);
    byte[] input = code.getBytes(StandardCharsets.US_ASCII);
    for (long step = current - 1; step <= current + 1; step++) {
        if (step <= lastUsedStep) continue;                          // 이미 쓴 칸은 거부
        byte[] expected = hotp(secret, step).getBytes(StandardCharsets.US_ASCII);
        if (MessageDigest.isEqual(expected, input)) {                // 상수 시간 비교
            return OptionalLong.of(step);                            // 호출한 쪽이 lastUsedStep으로 저장
        }
    }
    return OptionalLong.empty();
}
```

`String.equals` 대신 `MessageDigest.isEqual`을 쓰는 건 비교 시간으로 몇 번째 자리까지 맞았는지 새어 나가지 않게 하기 위해서다.

### 3) 무차별 대입: 6자리는 생각보다 약하다

6자리는 100만 가지다. 앞뒤 한 칸을 허용하면 한 번 시도에 맞을 확률이 약 3/1,000,000이다. 시도 횟수에 제한이 없으면 자동화로 금방 뚫린다.

- **계정 단위로 OTP 실패 횟수를 세고, 일정 횟수를 넘으면 잠근다.**
- **비밀번호 실패와 OTP 실패를 같은 기준으로 센다.** OTP 실패를 따로 세지 않으면, 비밀번호를 이미 아는 공격자에게 OTP 추측 기회를 무제한으로 주게 된다.
- 잠긴 계정은 OTP를 아예 검증하지 않는다. 잠긴 상태에서 맞는지 틀리는지 응답이 달라지면 그 차이로 추측이 계속된다.

### 4) 비밀 값 저장: 해시가 아니라 암호화

비밀번호는 원래 값을 다시 알 필요가 없으니 해시로 저장한다. TOTP 비밀 값은 **검증할 때마다 원래 값으로 HMAC을 계산해야** 하므로 해시로 저장할 수 없다.
양방향 암호화로 저장하고, 암호화 키는 DB와 분리된 곳(비밀 값 저장소, KMS)에 둔다. 해시와 암호화의 선택 기준은 [단방향 암호화 vs 양방향 암호화](/posts/encryption-hashing-symmetric-asymmetric/)에 정리했다.

- 비밀 값과 `otpauth` URI는 로그에 남기지 않는다.
- QR은 등록 화면에서 한 번만 보여 준다. 나중에 다시 조회하는 API를 만들지 않는다.

### 5) 휴대폰을 잃어버렸을 때

- **관리자 초기화**: 본인 확인 후 관리자가 OTP를 초기화하면, 다음 로그인 때 다시 등록한다. 초기화할 때 기존 세션도 함께 끊는다.
- **복구 코드**: 등록할 때 일회용 복구 코드 몇 개를 보여 주고, 서버에는 해시로 저장한다. 하나 쓰면 폐기한다.

복구 경로는 2단계 인증을 우회하는 문이기도 하다. 복구 경로가 1단계보다 쉬우면 2단계 인증 전체가 그 수준으로 내려간다.

## TOTP의 한계

- **실시간 피싱은 못 막는다.** 가짜 로그인 페이지가 사용자에게 받은 비밀번호와 6자리를 즉시 진짜 사이트에 넘기면 통과한다. 숫자가 30초 동안 유효하기 때문이다.
- **비밀 값이 서버에도 있다.** 서버 DB와 암호화 키가 같이 유출되면 모든 사용자의 숫자를 만들 수 있다.
- 피싱까지 막아야 한다면 **WebAuthn/패스키**처럼 접속한 사이트 주소에 묶인 공개키 방식이 다음 단계다. 비밀 값이 서버에 없고, 가짜 사이트에서는 서명이 만들어지지 않는다.

SHA1을 쓴다는 점은 걱정하지 않아도 된다. SHA1의 약점은 **충돌**(같은 해시를 내는 두 입력 찾기)이고, HMAC-SHA1의 안전성은 충돌 저항에 기대지 않는다.

## 예시: 운영 어드민 2단계 로그인

운영자 전용 어드민을 새로 만들면서 아이디·비밀번호 다음 단계로 TOTP를 붙였다. 첫 로그인이면 OTP 등록(QR) 화면으로 보내고, OTP 실패도 로그인 실패와 함께 세어 잠그며, 운영자가 휴대폰을 바꾸면 관리자가 OTP를 초기화해 다시 등록하게 했다.
토큰·세션 방식은 기존 서비스 어드민의 보안 정책과 같게 맞추고, 어드민 자체는 사내망에서만 접속되게 했다.

## 흔한 실수

- **1단계 통과 후 바로 실제 토큰을 준다.** 2단계는 화면에만 있고 API에는 없다.
- **등록 때 확인 입력을 받지 않는다.** 잘못 찍은 QR로 계정이 잠긴다.
- **OTP 실패 횟수를 세지 않거나 비밀번호와 따로 센다.** 6자리는 금방 뚫린다.
- **같은 칸의 숫자를 다시 받아 준다.** 엿본 숫자를 30초 안에 재사용할 수 있다.
- **비밀 값을 평문이나 해시로 저장한다.** 평문은 유출에 무방비고, 해시는 검증 자체가 안 된다.
- **`%06d` 없이 숫자를 문자열로 바꾼다.** 0으로 시작하는 숫자만 계속 실패한다.

## 정리

> TOTP는 서버와 휴대폰이 나눠 가진 비밀 값으로 **30초 단위 시각을 HMAC해서** 6자리를 만든다. 그래서 휴대폰이 오프라인이어도 서버와 같은 숫자가 나온다.
> 등록은 비밀 값을 QR로 한 번 옮기고 **첫 숫자를 맞혀야 끝나게** 하고, 로그인은 비밀번호 통과를 "2단계 대기" 상태로만 두었다가 OTP까지 맞으면 세션을 준다.
> 검증할 때는 앞뒤 한 칸 허용, 같은 칸 재사용 거부, 비밀번호와 합친 실패 횟수 제한, 비밀 값 암호화 저장을 함께 챙긴다.

## 참고

- [RFC 4226 — HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226)
- [RFC 6238 — TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238)
- [Google Authenticator — Key Uri Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format)
- [OWASP — Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
{% endraw %}
