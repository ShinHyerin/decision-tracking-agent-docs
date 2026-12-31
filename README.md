# 프로젝트 에이전트: 설계 문서

회의록에서 **지금 유효한 결정**을 가려내, 직원에게 할 일과 바뀐 결정을 글과 음성으로 알려주는 사내 AI 에이전트입니다. 결정과 어긋난 문서의 날짜는 승인받은 뒤에만 고칩니다.

이 저장소에는 설계 문서와 평가 자료만 있고, 소스코드는 따로 비공개로 관리합니다. 2026년 12월 31일 현재 7일 계획의 1일차로, 평가 자료를 만들고 개발 환경을 준비하고 있습니다.

## 기준 문서

**`docs/v3`가 현재 기준입니다.** 다른 문서와 내용이 다르면 v3를 따릅니다.

| 순서 | 문서 | 내용 |
| --- | --- | --- |
| 1 | [PRD](docs/v3/01-prd.md) | 문제, 사용자, 범위, 7일 계획, 기술 스택 |
| 2 | [요구사항정의서](docs/v3/02-requirements.md) | 요구사항(REQ, NFR), 비교 실험, 평가 질문 |
| 3 | [기능명세서](docs/v3/03-functional-spec.md) | 기능(FN)별 동작, 결정 상태 전이표, 권한 표 |
| 4 | [화면설계서](docs/v3/04-screen-design.md) | 화면(SCR) 그림과 동작 |
| 5 | [데이터베이스정의서](docs/v3/05-database.md) | 테이블 9개와 데이터 규칙 |
| 6 | [v3 교차 검토 결과](docs/v3/00-review-result.md) | v2에서 v3로 바뀐 내용과 이유 |

v3 문서에 나오는 '1~5번 탭'은 위의 1~5번 문서를 뜻합니다.

## 함께 볼 문서

| 문서 | 내용 | 상태 |
| --- | --- | --- |
| [개발 착수 계획](docs/dev-plan.md) | 폴더 구조, 일차별 작업, 시험 방법, v3 규칙의 빈틈 | 1일차 진행 중 |
| [정답표](docs/evaluation/answer-key.md) ([엑셀](docs/evaluation/answer-key.xlsx)) | 가상 회사의 직원, 회의, 결정, 질문 50개와 채점 정답 | 검토 의견 반영. 프로젝트 B는 아직 잠그기 전 |
| [회의록 A](docs/evaluation/meetings-a.md), [회의록 B](docs/evaluation/meetings-b.md) | 가상 회의록 24개와 업무 문서 4개 | 정답표와 맞춤. B는 아직 잠그기 전 |
| [정한 해석](docs/decisions.md) | v3의 빈틈을 어떻게 읽기로 했는지 | 계속 추가 |
| [외부 검토 요청문](docs/reviews/review-request.md) | ChatGPT 같은 외부 AI에게 붙여 넣을 글 | 사용 중 |
| [정답표 검토 결과](docs/reviews/answer-key-review.md) | 외부 검토 의견의 타당성, 정답표에서 고칠 내용, 추가 테스트 | 승인받아 정답표에 반영 |
| [회의록과 평가 질문 개선안](docs/reviews/meeting-notes-and-questions-proposal.md) | MB10·MB12 회의록 개선안, 질문 수정안, 자동 채점 기준 | 승인받아 회의록 24개와 정답표에 반영 |

정답표의 프로젝트 B는 최종 평가용입니다. B의 내용에 맞춰 규칙이나 프롬프트를 조정하지 않습니다.

## 지난 기록

기획이 바뀐 과정을 남긴 문서입니다. **현재 설계로 읽지 마세요.**

| 문서 | 언제의 기록인가 |
| --- | --- |
| [기획서](docs/proposal.md) | v1~v3 이전의 한 장 요약. 데이터 규모 등이 v3와 다름 |
| [설계 재검토 보고서](docs/reviews/design-review.md) | 7일 계획으로 줄이기 전의 검토 |
| [v2](docs/archive/v2) | 7일 계획으로 줄인 버전 |
| [v1](docs/archive/v1) | 7일 계획으로 줄이기 전 버전 |
| [초기 PRD](docs/archive/early/prd-draft.md), [심사 보고서](docs/archive/early/prd-review.md) | Confluence 기획서와 비교하던 이전 방향 |
