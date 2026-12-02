## 안녕하세요 👋

Java / Spring Boot 백엔드 개발자를 준비하고 있습니다.
데이터가 어긋나지 않는 구조와, 문제의 원인을 증거로 찾는 방식에 관심이 많습니다.

### 🏥 [inpatient-service](https://github.com/SEOUL-IT-HIS/inpatient-service) · 팀 프로젝트 (10명, 2026.07~10)
10개 마이크로서비스로 나눈 병원정보시스템(HIS)에서 **입원·병동 서비스의 백엔드 전체와 일부 프론트엔드**를 맡았습니다.
- 입원요청 수신 → 병상배정 → 입원 확정 → 퇴원까지 상태 흐름을 구현하고, 응급·외래·수납·검사 서비스와 REST/Kafka로 연동 (REST API 59개, Kafka 토픽 8개)
- 병상배정·퇴원 처리를 `@Transactional`로 묶고, 이벤트는 **커밋 후 발행**해 DB와 메시지의 일관성 확보
- 간호기록 5종의 변경이력을 **AOP**로 분리, H2 테스트 56개로 검증
- 통합 테스트에서 찾은 문제(Kafka 자동설정 누락, 시간대 오차, PATCH 미지원 등)를 원인 분석 후 수정
- Spring Boot 4 · Spring Data JPA · MyBatis · Kafka · Redis · Oracle · Next.js

### 📚 [study-room-reservation](https://github.com/youngeiya/study-room-reservation/tree/portfolio) · 개인 프로젝트 (2026.11~12)
동시에 신청해도 정원과 규칙이 깨지지 않는 자습실 예약 서비스. 설계·백엔드·프론트엔드·Docker·AWS EC2 배포까지 혼자 진행했습니다.
- 동시 신청 시 정원 초과를 **낙관적 락**(version 컬럼)으로 방지, 실제 DB 통합 테스트로 검증
- "하루 1건" 규칙은 공통 행 갱신과 **부분 유니크 인덱스**로 서로 다른 자습실 동시 신청까지 방어
- 저장소를 추상화해 JSON → Oracle → PostgreSQL 교체 시에도 업무 규칙 코드는 그대로 유지
- 단위 129개 · E2E 35개 · DB 통합 9개 시나리오 테스트
- Vue 3 · NestJS · PostgreSQL · Docker Compose · nginx · AWS EC2
- 설계 검토와 코드 작성에 AI 도구(Claude Code)를 활용했습니다.

### 🌱 [spring-board](https://github.com/youngeiya/spring-board)
Spring Boot 기반 회원/게시판/댓글 CRUD 학습 프로젝트

### 📝 Study
- [Java 학습 기록](https://github.com/youngeiya/Goal-Pangyo-2026)
- [알고리즘 풀이](https://github.com/youngeiya/milla_codingTest)
