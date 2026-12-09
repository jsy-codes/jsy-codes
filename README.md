# Java / Spring 백엔드 개발자를 준비하고 있습니다

컴퓨터공학 전공 · 2027년 2월 졸업 예정 · 병역필(만기 전역)

📝 [Blog](https://jsy-codes.github.io/) · ✉️ port9746@gmail.com

문제를 **재현하고, 수치로 확인하고, 고치고, 한계까지 기록**하는 방식으로 일합니다.
화면에는 보이지 않지만 틀리면 곤란한 곳(동시성, 정합성, 성능)을 만드는 일에 끌립니다.

---

## Projects

### [book-lecture-shop](https://github.com/jsy-codes/book-lecture-shop)
책 구매자에게 강의 수강권을 주는 쇼핑몰 서버
`Java 21` `Spring Boot` `JPA` `QueryDSL` `MySQL` `Redis` `Testcontainers`

- 재고·결제·수강권의 동시성 문제를 테스트로 먼저 재현한 뒤, 같은 조건에서 방식을 비교해 선택했습니다. (재고 10개에 주문 50건 동시 요청)
- 결제는 외부 호출을 트랜잭션 밖에 두고, **멱등성 키**로 중복을 막고, 응답 유실은 `UNKNOWN`으로 두어 재확인·보상 취소합니다.
- 주문 목록 N+1 쿼리 **1,102문 → 2문**, 강의 진도 저장 처리량 **10스레드 기준 초당 342건 → 15,400건** (로컬 측정)
- 판단 근거와 한계는 README와 `docs/adr` 설계 문서 6편에 남겼습니다.

### [Flowork](https://github.com/jsy-codes/flowork)
채팅, Task, 활동 기록을 하나로 묶어 팀원별 기여를 자동으로 집계하는 협업 플랫폼
`Java 17` `Spring Boot` `STOMP/SockJS` `JWT` `JPA` `MySQL` `Redis`

- 기여 집계를 **채팅방 단위**로 분리하고, 멤버 수와 무관하게 `GROUP BY` 한 번으로 계산합니다.
- 되돌릴 수 있는 지표(완료 Task 수)는 로그가 아니라 **현재 상태 기준**으로 계산합니다.
- 활동 로그는 `AFTER_COMMIT` + `@Async`로 기록해 롤백된 요청의 로그가 남지 않게 하고, 이를 통합 테스트로 고정했습니다.
- 집계 결과는 Redis에 캐싱하되, 커밋 후 무효화하고 Redis 장애 시 DB로 대체합니다.

---

## Writing

- [Blog](https://jsy-codes.github.io/): <블로그 소개, 예: 커밋 단위로 "왜 이 코드가 필요한지, 어떻게 동작하는지"를 정리한 학습 노트. GitHub Actions로 예약 발행.>
- [ADR 6편](https://github.com/jsy-codes/book-lecture-shop/tree/main/docs/adr): 재고 락 선택, 결제 흐름, 조회 성능, 수강권 동시성, 진도 저장 write-behind

---

## 이렇게 일합니다

- 감이 아니라 **측정**으로 고릅니다. 한 곳을 고치면 병목이 다음 곳으로 옮겨가므로 단계마다 잽니다.
- 선택의 **대가를 숨기지 않습니다.** 무엇을 포기했는지 문서와 테스트로 남깁니다.
- AI 도구를 쓰더라도 **제가 설명할 수 있는 코드**만 남깁니다.

> 모든 성능 수치는 로컬 Docker 환경에서 측정한 값이라, 절대값보다 전후 비교로 읽어 주세요.

---

## 자격

| 자격 | 취득 |
|---|---|
| 정보처리기사 | 2026.09 |
| TOPCIT 585점 (응시자 평균 392점) | 2026.10 |
| SQLD | 2025.09 |

---

## Tech

| 구분 | 기술 |
|---|---|
| Backend | Java, Spring Boot, Spring Security(JWT), JPA, QueryDSL, WebSocket(STOMP) |
| Data | MySQL, Flyway, Redis, Caffeine |
| Test | JUnit5, Testcontainers |
| Infra | Docker, Docker Compose, GitHub Actions, Micrometer |
