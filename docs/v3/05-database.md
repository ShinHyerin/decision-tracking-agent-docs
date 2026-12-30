# 데이터베이스정의서

테이블은 9개입니다. 7일 안에 만들 수 있도록 팀, 프로젝트, 참석자처럼 단순한 정보는 따로 테이블을 만들지 않고 컬럼으로 넣었습니다. 노션이 원본이고, 이 데이터베이스에는 검색용 사본, 뽑은 결정, 이 서비스에만 있는 기록을 저장합니다. 기준 DB는 PostgreSQL이고, 뜻이 가까운 글을 찾는 데는 pgvector 확장 기능을 씁니다.

## 테이블 관계

![발언 기록이 회의와 결정 항목을 잇는다 (테이블 9개의 주요 관계)](images/05-database-1.png)

*그림: 발언 기록이 회의와 결정 항목을 잇는다 (테이블 9개의 주요 관계)*

chunks · 검색용 조각\
meetings · 회의록\
tasks · 할 일\
documents · 노션 문서\
decision\_events · 회의에서 한 말과 결정권\
users · 직원, 팀, 역할\
edit\_proposals · 수정안과 승인 기록\
decision\_items · 결정 항목\
questions · 질문, 답변, 근거\
N · 0..1 · 1 · N · N · 0..1 · 1 · N · N · 0..1 · 1 · N · N · 0..1 · 1 · N · N · 1 · N · 1 · 문서 담당자

1과 N은 ‘하나’와 ‘여러 개’, 0..1은 ‘없거나 하나’라는 뜻입니다. 그림에는 주요 관계만 그렸고, 나머지 연결은 아래 컬럼 표의 FK에 있습니다.

| 테이블 | 담는 것 | 쓰기 시작하는 날 | 쓰는 기능 |
| --- | --- | --- | --- |
| users | 가상 직원, 팀, 역할 | 2일차 | FN-005, FN-014 |
| meetings | 노션에서 가져온 회의록 | 2일차 | FN-001, FN-003 |
| chunks | 검색용으로 나눈 회의록과 문서 조각 | 2일차 | FN-002 |
| questions | 질문, 답변, 근거 | 2일차 | FN-002, FN-003 |
| decision\_items | 결정 항목 | 3일차 | FN-009, FN-012 |
| decision\_events | 회의마다 나온 발언 | 3일차 | FN-009 |
| tasks | 할 일 | 4일차 | FN-006, FN-007 |
| documents | 일정표, 기획서 같은 노션 문서 | 2일차 | FN-001, FN-002, FN-013 |
| edit\_proposals | 수정안과 승인 기록 | 5일차 | FN-011, FN-013 |

정확도 비교(FN-004)의 정답표와 결과는 DB가 아니라 파일로 관리합니다. 팀이 늘어나도 users.team에 새 이름을 넣으면 되고, 쓸 수 있는 팀 이름과 결정 종류별 결정권은 설정 파일 한 곳에서 관리합니다.

## 테이블 정의

PK는 행을 구분하는 고유 번호, FK는 다른 테이블을 가리키는 번호입니다. 시각은 모두 시간대를 포함해 저장합니다.

### users (직원)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 직원 번호 |
| name | VARCHAR(50) | O | UNIQUE | 이름. 로그인 화면에서 고르고, 회의록의 담당자 이름과 맞춰 봄 |
| team | VARCHAR(50) | O |  | 소속 팀. 예: 기획팀 |
| role | VARCHAR(10) | O | 기본값 MEMBER | MEMBER(팀원), LEAD(소속 팀의 팀장) |

### meetings (회의록)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 회의록 번호 |
| notion\_page\_id | VARCHAR(36) | O | UNIQUE | 노션 페이지 번호 |
| project | VARCHAR(50) | O |  | 프로젝트 이름. 개발용 A와 평가용 B를 구분 |
| attendees | JSONB | O |  | 참석자 목록. 직원 번호, 이름, 그날의 팀과 직책 |
| visibility | VARCHAR(10) | O | 기본값 LEAD\_ONLY | 공개 범위: ALL, LEAD\_ONLY. 회의록에 적혀 있지 않으면 좁은 쪽으로 둠 |
| title | VARCHAR(200) | O |  | 회의 이름 |
| started\_at | TIMESTAMPTZ | O |  | 회의 시각. 발언의 순서를 정하는 기준. 같은 프로젝트에서 겹치지 않게 함 |
| content | TEXT | O |  | 회의록 본문 |
| content\_hash | CHAR(64) | O |  | 본문이 바뀌었는지 비교하는 값 |
| notion\_url | TEXT | O |  | 근거를 눌렀을 때 열 주소 |
| synced\_at | TIMESTAMPTZ | O | 기본값 now() | 마지막으로 가져온 시각 |

### chunks (검색용 조각)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 조각 번호 |
| meeting\_id | BIGINT |  | FK → meetings.id | 회의록 조각이면 채움 |
| document\_id | BIGINT |  | FK → documents.id | 문서 조각이면 채움. 둘 중 하나만 있어야 함(CHECK 제약) |
| chunk\_no | INT | O | 원본 번호와 묶어 UNIQUE | 원본 안에서의 순서 |
| content | TEXT | O |  | 조각 내용 |
| embedding | VECTOR | O |  | 뜻을 숫자로 바꾼 값. 길이는 임베딩 모델을 고른 뒤 정함 |

### tasks (할 일)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 할 일 번호 |
| project | VARCHAR(50) | O |  | 프로젝트 이름 |
| meeting\_id | BIGINT | O | FK → meetings.id | 가장 최근 근거 회의록 |
| decision\_item\_id | BIGINT |  | FK → decision\_items.id | 이 할 일이 따르는 결정 항목. 없으면 비움 |
| assignee\_id | BIGINT |  | FK → users.id | 담당자. 원문에 이름이 없으면 비움 |
| title | VARCHAR(200) | O |  | 할 일 |
| title\_key | VARCHAR(200) | O |  | 띄어쓰기와 문장 부호를 뺀 제목. 같은 할 일을 찾는 데 사용 |
| due\_date | DATE |  |  | 마감일. 회의록에 없으면 비움 |
| status | VARCHAR(10) | O | 기본값 TODO | TODO, CANCELED |
| source\_text | TEXT | O |  | 할 일을 뽑은 원래 문장 |

### decision\_items (결정 항목)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 항목 번호 |
| project | VARCHAR(50) | O |  | 프로젝트 이름 |
| name | VARCHAR(100) | O | project와 묶어 UNIQUE | 대표 이름. 예: 정식 출시일 |
| target | VARCHAR(50) | O |  | 대상. 예: 정식, 베타, 내부 QA |
| kind | VARCHAR(50) | O |  | 종류. 예: 시작일, 마감일, 범위 |
| aliases | TEXT\[\] | O | 기본값 빈 목록 | 회의록에 나온 다른 이름. 예: 오픈 일정 |
| owner\_team | VARCHAR(50) |  |  | 확정하는 팀장의 팀. 설정 파일에서 채우며, 비어 있으면 자동으로 확정하지 않음 |
| agree\_teams | TEXT\[\] | O | 기본값 빈 목록 | 동의가 필요한 팀장의 팀. 설정 파일에서 채움 |

### decision\_events (결정 발언)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 발언 번호 |
| decision\_item\_id | BIGINT |  | FK → decision\_items.id | 결정 항목. AMBIGUOUS이면 비움 |
| match\_result | VARCHAR(10) | O |  | 대상 찾기 결과: MATCH, NEW, AMBIGUOUS |
| meeting\_id | BIGINT | O | FK → meetings.id | 발언이 나온 회의. 공개 범위도 이 회의를 따름 |
| event\_type | VARCHAR(10) | O |  | CONFIRM, PROPOSE, REJECT, KEEP, DEFER, REVOKE |
| target\_type | VARCHAR(10) |  |  | REJECT, KEEP, DEFER, REVOKE의 대상: PROPOSAL, DECISION |
| value\_text | TEXT |  |  | 값. 예: 1월 22일 |
| value\_date | DATE |  |  | 값이 날짜일 때 비교하는 칸 |
| condition\_text | TEXT |  |  | 조건부 결정의 조건 |
| effective\_from | TIMESTAMPTZ | O |  | 효력이 시작되는 시각. 따로 없으면 회의 시각 |
| speaker\_id | BIGINT |  | FK → users.id | 발언자. 원문에 없으면 비움 |
| decided\_by | BIGINT |  | FK → users.id | 확정한 사람. 원문에 없으면 비움 |
| agreed\_by | BIGINT\[\] | O | 기본값 빈 목록 | 동의한 사람의 직원 번호 |
| authority\_text | TEXT |  |  | 확정과 동의가 적힌 원문 문장 |
| authority | VARCHAR(10) | O | 기본값 MISSING | 결정권 확인 결과: OK, MISSING |
| related\_teams | TEXT\[\] | O | 기본값 빈 목록 | 원문에 이름이 적힌 관련 팀 |
| source\_text | TEXT | O |  | 발언을 뽑은 원래 문장 |

유효 상태(CURRENT, WAITING, NEEDS\_REVIEW, SUPERSEDED, REVOKED)는 저장하지 않고 이 표의 발언으로 계산합니다.

### documents (노션 문서)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 문서 번호 |
| notion\_page\_id | VARCHAR(36) | O | UNIQUE | 노션 페이지 번호 |
| project | VARCHAR(50) | O |  | 프로젝트 이름 |
| title | VARCHAR(200) | O |  | 문서 이름. 이번 버전의 문서는 모두 전체 공개 |
| owner\_id | BIGINT | O | FK → users.id | 담당자. 수정안을 승인할 수 있는 사람 |
| content | TEXT | O |  | 문서 본문 |
| content\_hash | CHAR(64) | O |  | 본문이 바뀌었는지 비교하는 값 |
| notion\_url | TEXT | O |  | 노션 주소 |
| synced\_at | TIMESTAMPTZ | O | 기본값 now() | 마지막으로 가져온 시각 |

### edit\_proposals (수정안)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 수정안 번호 |
| document\_id | BIGINT | O | FK → documents.id | 고칠 문서 |
| decision\_item\_id | BIGINT | O | FK → decision\_items.id | 문장이 말하는 결정 항목 |
| decision\_event\_id | BIGINT |  | FK → decision\_events.id, 삭제되면 비움 | 수정안을 만들 때 유효했던 발언 |
| source\_meeting\_id | BIGINT | O | FK → meetings.id | 근거 회의. 전체 공개인지 다시 확인 |
| notion\_block\_id | VARCHAR(36) | O |  | 문장이 있는 노션 블록 |
| before\_text | TEXT | O |  | 지금 문장 |
| after\_text | TEXT | O |  | 고칠 문장 |
| decided\_date | DATE | O |  | 수정안을 만들 때 유효했던 날짜 |
| status | VARCHAR(10) | O | 기본값 PENDING | 기능명세서의 수정안 상태 7가지 |
| approved\_by | BIGINT |  | FK → users.id | 승인한 사람 |
| approved\_at | TIMESTAMPTZ |  |  | 승인한 시각 |
| applying\_at | TIMESTAMPTZ |  |  | 노션 반영을 시작한 시각. 멈춘 수정안을 찾는 데 사용 |
| applied\_at | TIMESTAMPTZ |  |  | 노션에 반영된 것을 확인한 시각 |
| created\_at | TIMESTAMPTZ | O | 기본값 now() | 수정안을 만든 시각 |

### questions (질문과 답변)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 질문 번호 |
| user\_id | BIGINT | O | FK → users.id | 질문한 사람 |
| question | VARCHAR(500) | O |  | 질문 |
| answer | TEXT |  |  | 답변. 실패하면 비움 |
| sources | JSONB | O | 기본값 빈 목록 | 근거 목록. 회의록이나 문서의 번호와 인용 문장 |
| used\_tools | TEXT\[\] | O | 기본값 빈 목록 | 쓴 도구: TASK, SEARCH, DECISION, MISMATCH |
| response\_ms | INT |  |  | 답변까지 걸린 시간(1000분의 1초) |
| token\_count | INT |  |  | 쓴 토큰 수. 비용 계산용 |
| created\_at | TIMESTAMPTZ | O | 기본값 now() | 질문한 시각 |

## 데이터 규칙

- **유효한 결정은 하나:** 상태를 계산하는 함수가 결정 항목마다 CURRENT를 최대 1개만 돌려줍니다. 상태 전이 시험 16개로 확인합니다.
- **볼 때마다 계산:** 발언을 회의 시각 순서로 읽고 지금 시각을 기준으로 계산합니다. 사용자에게 답할 때는 그 사람이 볼 수 있는 회의의 발언만, 수정안을 만들 때는 모든 발언을 사용합니다.
- **결정권:** authority가 OK이려면 decided\_by와 authority\_text가 반드시 있어야 합니다(CHECK 제약).
- **대상이 불분명한 발언:** match\_result가 AMBIGUOUS이면 decision\_item\_id가 비어 있어야 하고, 나머지는 반드시 있어야 합니다(CHECK 제약).
- **승인 잠금:** status가 APPROVED, APPLYING, APPLIED, FAILED이면 approved\_by와 approved\_at이 반드시 있어야 합니다(CHECK 제약).
- **중복 실행 방지:** status를 APPROVED에서 APPLYING으로 바꾸는 데 성공한 요청만 노션을 고칩니다.
- **중복 수정안 방지:** 같은 문장(notion\_block\_id)에 PENDING, APPROVED, APPLYING인 수정안은 1개만 둡니다(조건부 UNIQUE 인덱스).
- **수정 직전 확인:** approved\_by가 지금의 문서 담당자인지, 근거 회의가 ALL인지, 유효한 발언과 날짜가 decision\_event\_id, decided\_date와 같은지 확인합니다.
- **멈춘 수정안:** applying\_at에서 2분이 지난 APPLYING은 노션을 다시 읽어 상태를 정합니다.
- **중복 수집 방지:** content\_hash가 같으면 본문을 다시 처리하지 않습니다. 다르면 그 회의록의 조각과 발언을 새로 만들고, 할 일은 그 프로젝트의 회의록을 시각 순서로 다시 읽어 만듭니다.
- **권한:** 결정과 할 일은 근거 회의의 visibility를 따릅니다. visibility와 attendees는 본문이 같아도 매번 새로 저장합니다.
- **인덱스:** 자료가 적어 위의 UNIQUE만 만들고, 조각은 색인 없이 모두 비교합니다.

### 나중에 나눌 테이블

기능을 늘릴 때 팀, 프로젝트와 참여자, 회의 참석자, 결정의 영향, 문서 속 결정 값, 수정안 기록, 답변의 근거를 별도 테이블로 나눕니다. 할 일의 완료 표시와 문서별 공개 범위도 그때 추가합니다.
