# log-pipeline 역할 종료

2026-11-27 목표 구조에서는 독립 log-pipeline 서비스를 실행하지 않는다. 기존 구현·계약·실행 문서의 삭제 상태를 유지하고, 이 README만 새 책임 경계를 안내한다.

| 책임 | 담당 |
|---|---|
| 인증·인가 결과 생성과 감사 DB 저장 | backend |
| 전달 대기·HTTP 전송·수신 확인·재시도 | backend |
| 수신 중복 제거·이벤트·분석 작업 저장 | uba-analyzer |
| 행동 집계·과거 이력·Jev 판정·보고서 | uba-analyzer |

데이터 경로는 PostgreSQL 감사 기록 → 내부 HTTP → UBA 전용 PostgreSQL이다. 일반 운영 로그는 앱의 회전 파일에 남긴다.

새 실행 코드나 기존 파이프라인을 복원하지 않았다. .agents·.codex는 현재 책임 경계와 공통 적용 기준으로 동기화한다. 이곳에 설치된 Python 역할은 uba-analyzer 작업을 안내하며 폐기한 런타임을 복원하지 않는다. 애플리케이션 구조 전환 자체는 아직 구현 전이다.

[참고 코드 적용 기준](../backend/docs/reference-adoption.md)과 [모니터링 설계](../backend/docs/monitoring-design.md)를 따른다. 전달 대기와 분석 진행 상태는 각각 backend와 UBA에서 관측한다. log-pipeline을 모니터링 서비스로 다시 도입하지 않는다.
