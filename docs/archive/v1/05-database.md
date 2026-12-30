# 데이터베이스정의서

테이블은 17개입니다. 노션이 원본이고, 이 데이터베이스에는 검색용 사본, 회의록에서 뽑은 결정, 이 서비스에만 있는 기록(완료 표시, 승인, 질문)을 저장합니다. 기준 DB는 PostgreSQL이고, 뜻이 가까운 글을 찾는 데는 pgvector 확장 기능을 씁니다.

## 테이블 관계

![테이블 17개의 주요 관계](images/05-database-1.png)

*그림: 테이블 17개의 주요 관계*

1과 N은 ‘하나’와 ‘여러 개’, 0..1은 ‘없거나 하나’라는 뜻입니다. 그림에는 주요 관계만 그렸고, 나머지 연결은 아래 컬럼 표의 FK에 있습니다.

| 묶음 | 테이블 | 담는 것 | 쓰기 시작하는 단계 | 쓰는 기능 |
| --- | --- | --- | --- | --- |
| 조직 | departments | 팀 | 1 | FN-014 |
| 조직 | users | 가상 직원과 역할 | 1 (로그인은 3) | FN-005, FN-014 |
| 조직 | projects | 프로젝트 | 1 | FN-012, FN-014 |
| 조직 | project\_members | 프로젝트 참여자 | 1 | FN-014 |
| 회의 | meetings | 노션에서 가져온 회의록 | 1 | FN-001, FN-003 |
| 회의 | meeting\_departments | 회의에 참석한 팀 | 1 | FN-009 |
| 회의 | meeting\_chunks | 검색용으로 나눈 회의록 조각 | 1 | FN-002 |
| 결정 | decision\_items | 결정 항목 | 2 | FN-009, FN-012 |
| 결정 | decision\_events | 회의마다 나온 발언 | 2 | FN-009, FN-015 |
| 결정 | decision\_impacts | 회의록에 적힌 관련 팀과 직원 | 3 | FN-009 |
| 결정 | tasks | 할 일 | 3 | FN-006, FN-007, FN-008 |
| 문서 | documents | 일정표, 기획서 같은 노션 문서 | 5 | FN-013 |
| 문서 | document\_claims | 문서 문장에서 뽑은 결정 항목과 값 | 5 | FN-013 |
| 문서 | edit\_proposals | 수정안과 승인 기록 | 5 | FN-011, FN-013 |
| 문서 | proposal\_logs | 수정안 상태가 바뀐 기록 | 5 | FN-011 |
| 질문 | questions | 질문과 답변 | 1 | FN-002 |
| 질문 | question\_sources | 답변에 쓴 근거 | 1 | FN-003 |

정확도 비교(FN-004)의 정답표와 결과는 DB가 아니라 파일로 관리합니다.

## 테이블 정의

PK는 행을 구분하는 고유 번호, FK는 다른 테이블을 가리키는 번호입니다. 시각은 모두 시간대를 포함해 저장합니다.

### users (직원)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 직원 번호 |
| email | VARCHAR(255) | O | UNIQUE | 로그인 이메일 |
| password\_hash | VARCHAR(255) | O |  | 해시로 바꾼 비밀번호 |
| name | VARCHAR(50) | O | UNIQUE | 이름. 회의록의 담당자 이름과 맞춰 봄 |
| department\_id | BIGINT | O | FK → departments.id | 소속 팀 |
| role | VARCHAR(10) | O | 기본값 MEMBER | MEMBER(팀원), LEAD(소속 팀의 팀장) |
| job\_title | VARCHAR(50) |  |  | 직무. 권한에는 쓰지 않음 |
| created\_at | TIMESTAMPTZ | O | 기본값 now() | 만든 시각 |

### departments (팀)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 팀 번호 |
| name | VARCHAR(50) | O | UNIQUE | 팀 이름. 새 팀은 행을 추가 |

### projects (프로젝트)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 프로젝트 번호 |
| name | VARCHAR(100) | O | UNIQUE | 프로젝트 이름 |

### project\_members (프로젝트 참여자)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| project\_id | BIGINT | O | PK, FK → projects.id | 프로젝트 |
| user\_id | BIGINT | O | PK, FK → users.id | 참여 직원 |

### meetings (회의록)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 회의록 번호 |
| notion\_page\_id | VARCHAR(36) | O | UNIQUE | 노션 페이지 번호 |
| project\_id | BIGINT | O | FK → projects.id | 프로젝트 |
| visibility | VARCHAR(10) | O | 기본값 PROJECT | 공개 범위: ALL, PROJECT, LEAD\_ONLY |
| title | VARCHAR(200) | O |  | 회의 이름 |
| started\_at | TIMESTAMPTZ | O |  | 회의 시각. 발언의 순서를 정하는 기준 |
| content | TEXT | O |  | 회의록 본문 |
| content\_hash | CHAR(64) | O |  | 본문이 바뀌었는지 비교하는 값 |
| notion\_url | TEXT | O |  | 근거를 눌렀을 때 열 주소 |
| notion\_edited\_at | TIMESTAMPTZ | O |  | 노션에서 마지막으로 고친 시각 |
| synced\_at | TIMESTAMPTZ | O | 기본값 now() | 마지막으로 가져온 시각 |

### meeting\_departments (참석 팀)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| meeting\_id | BIGINT | O | PK, FK → meetings.id | 회의록 |
| department\_id | BIGINT | O | PK, FK → departments.id | 참석한 팀 |

### meeting\_chunks (회의록 조각)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 조각 번호 |
| meeting\_id | BIGINT | O | FK → meetings.id | 원래 회의록 |
| chunk\_no | INT | O | meeting\_id와 묶어 UNIQUE | 회의록 안에서의 순서 |
| content | TEXT | O |  | 조각 내용 |
| embedding | VECTOR | O |  | 뜻을 숫자로 바꾼 값. 길이는 임베딩 모델을 고른 뒤 정함 |

### tasks (할 일)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 할 일 번호 |
| meeting\_id | BIGINT | O | FK → meetings.id | 가장 최근 근거 회의록 |
| decision\_item\_id | BIGINT |  | FK → decision\_items.id | 이 할 일이 따르는 결정 항목. 없으면 비움 |
| assignee\_id | BIGINT |  | FK → users.id | 담당자. 원문에 이름이 없으면 비움 |
| title | VARCHAR(200) | O |  | 할 일 |
| due\_date | DATE |  |  | 마감일. 회의록에 없으면 비움 |
| status | VARCHAR(10) | O | 기본값 TODO | TODO, DONE, CANCELED |
| source\_text | TEXT | O |  | 할 일을 뽑은 원래 문장 |
| completed\_at | TIMESTAMPTZ |  |  | 완료로 표시한 시각 |

### decision\_items (결정 항목)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 항목 번호 |
| project\_id | BIGINT | O | FK → projects.id | 프로젝트 |
| name | VARCHAR(100) | O | project\_id와 묶어 UNIQUE | 대표 이름. 예: 정식 출시일 |
| target | VARCHAR(50) | O |  | 대상. 예: 정식, 베타, 내부 QA |
| kind | VARCHAR(50) | O |  | 종류. 예: 시작일, 마감일, 범위 |
| aliases | TEXT\[\] | O | 기본값 빈 목록 | 회의록에 나온 다른 이름. 예: 오픈 일정 |
| owner\_department\_id | BIGINT |  | FK → departments.id | 이 결정을 담당하는 팀. 모르면 비우고 사람이 확인 |
| possible\_same\_item\_id | BIGINT |  | FK → decision\_items.id | 같은 항목일 수 있어 확인이 필요한 항목 |

### decision\_events (결정 발언)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 발언 번호 |
| decision\_item\_id | BIGINT | O | FK → decision\_items.id | 결정 항목 |
| meeting\_id | BIGINT | O | FK → meetings.id | 발언이 나온 회의. 공개 범위도 이 회의를 따름 |
| event\_type | VARCHAR(10) | O |  | CONFIRM, PROPOSE, REJECT, KEEP, DEFER, REVOKE |
| value\_text | TEXT |  |  | 값. 예: 1월 22일 |
| value\_date | DATE |  |  | 값이 날짜일 때 비교하는 칸 |
| condition\_text | TEXT |  |  | 조건부 결정의 조건 |
| effective\_from | TIMESTAMPTZ | O |  | 효력이 시작되는 시각. 따로 없으면 회의 시각 |
| source\_text | TEXT | O |  | 발언을 뽑은 원래 문장 |
| validity | VARCHAR(12) |  |  | CONFIRM일 때만 저장하는 유효 상태 6가지 |
| reviewed\_by | BIGINT |  | FK → users.id | 확인한 팀장 |
| reviewed\_at | TIMESTAMPTZ |  |  | 확인한 시각 |
| recorded\_at | TIMESTAMPTZ | O | 기본값 now() | 이 DB에 저장한 시각 |

### decision\_impacts (회의록에 적힌 영향)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 영향 번호 |
| decision\_event\_id | BIGINT | O | FK → decision\_events.id | 원인이 된 결정 발언 |
| department\_id | BIGINT | O | FK → departments.id | 관련 팀 |
| user\_id | BIGINT |  | FK → users.id | 원문에 이름이 있는 직원 |
| source\_text | TEXT | O |  | 영향이 적힌 원래 문장 |

같은 결정 항목에 연결된 영향(LINKED)은 tasks와 document\_claims에서 조회하므로 따로 저장하지 않습니다.

### documents (노션 문서)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 문서 번호 |
| notion\_page\_id | VARCHAR(36) | O | UNIQUE | 노션 페이지 번호 |
| project\_id | BIGINT | O | FK → projects.id | 프로젝트 |
| visibility | VARCHAR(10) | O | 기본값 PROJECT | 공개 범위: ALL, PROJECT, LEAD\_ONLY |
| title | VARCHAR(200) | O |  | 문서 이름 |
| owner\_id | BIGINT | O | FK → users.id | 담당자. 수정안을 승인할 수 있는 사람 |
| content | TEXT | O |  | 문서 본문 |
| content\_hash | CHAR(64) | O |  | 본문이 바뀌었는지 비교하는 값 |
| notion\_url | TEXT | O |  | 노션 주소 |
| notion\_edited\_at | TIMESTAMPTZ | O |  | 노션에서 마지막으로 고친 시각 |
| synced\_at | TIMESTAMPTZ | O | 기본값 now() | 마지막으로 가져온 시각 |

### document\_claims (문서 속 결정 값)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 번호 |
| document\_id | BIGINT | O | FK → documents.id | 문서 |
| decision\_item\_id | BIGINT | O | FK → decision\_items.id | 문장이 말하는 결정 항목 |
| notion\_block\_id | VARCHAR(36) | O | document\_id, decision\_item\_id와 묶어 UNIQUE | 문장이 있는 노션 블록 |
| sentence | TEXT | O |  | 원래 문장 |
| value\_text | TEXT | O |  | 문서에 적힌 값 |
| value\_date | DATE |  |  | 값이 날짜일 때 비교하는 칸 |

### edit\_proposals (수정안)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 수정안 번호 |
| decision\_event\_id | BIGINT | O | FK → decision\_events.id | 고쳐야 하는 이유가 된 결정 |
| document\_claim\_id | BIGINT | O | FK → document\_claims.id | 고칠 문장 |
| before\_text | TEXT | O |  | 지금 문장 |
| after\_text | TEXT | O |  | 고칠 문장 |
| status | VARCHAR(10) | O | 기본값 PENDING | 기능명세서의 수정안 상태 7가지 |
| approved\_by | BIGINT |  | FK → users.id | 승인한 사람 |
| approved\_at | TIMESTAMPTZ |  |  | 승인한 시각 |
| applied\_at | TIMESTAMPTZ |  |  | 노션에 반영된 것을 확인한 시각 |
| created\_at | TIMESTAMPTZ | O | 기본값 now() | 수정안을 만든 시각 |

### proposal\_logs (수정안 기록)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 기록 번호 |
| proposal\_id | BIGINT | O | FK → edit\_proposals.id | 수정안 |
| actor\_id | BIGINT |  | FK → users.id | 바꾼 사람. 시스템이 바꾸면 비움 |
| from\_status | VARCHAR(10) |  |  | 이전 상태. 처음 만들 때는 비움 |
| to\_status | VARCHAR(10) | O |  | 바뀐 상태 |
| message | TEXT |  |  | 실패하거나 거부된 이유 |
| created\_at | TIMESTAMPTZ | O | 기본값 now() | 바뀐 시각 |

### questions (질문과 답변)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 질문 번호 |
| user\_id | BIGINT | O | FK → users.id | 질문한 사람. 1\~2단계에서는 개발용 메뉴에서 고른 직원 |
| question | VARCHAR(500) | O |  | 질문 |
| answer | TEXT |  |  | 답변. 실패하면 비움 |
| used\_tools | TEXT\[\] | O | 기본값 빈 목록 | 쓴 도구: TASK, SEARCH, DECISION, MISMATCH |
| response\_ms | INT |  |  | 답변까지 걸린 시간(1000분의 1초) |
| token\_count | INT |  |  | 쓴 토큰 수. 비용 계산용 |
| created\_at | TIMESTAMPTZ | O | 기본값 now() | 질문한 시각 |

### question\_sources (답변의 근거)

| 컬럼 | 타입 | 필수 | 키, 제약 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | O | PK, 자동 증가 | 근거 번호 |
| question\_id | BIGINT | O | FK → questions.id | 질문 |
| meeting\_id | BIGINT | O | FK → meetings.id | 근거 회의록 |
| chunk\_id | BIGINT |  | FK → meeting\_chunks.id | 근거 조각. 조각을 다시 만들면 비움 |
| quote | TEXT | O |  | 인용 문장. 조각이 바뀌어도 남음 |

## 데이터 규칙

- **유효한 결정은 하나:** 결정 항목마다 validity가 CURRENT인 발언은 최대 1개입니다(조건부 UNIQUE 인덱스).
- **재계산:** 발언이 추가되거나 바뀌면 그 항목의 발언을 회의 시각 순서로 다시 계산합니다. 한 번에 처리해 일부만 바뀌는 경우를 막습니다. 팀장이 확정한 결과는 유지합니다.
- **승인 잠금:** status가 APPROVED, APPLYING, APPLIED, FAILED이면 approved\_by와 approved\_at이 반드시 있어야 합니다(CHECK 제약).
- **중복 실행 방지:** status를 APPROVED에서 APPLYING으로 바꾸는 데 성공한 요청만 노션을 고칩니다.
- **중복 수집 방지:** content\_hash가 같으면 다시 처리하지 않습니다. 다르면 그 회의록의 조각과 발언을 새로 만듭니다. 직원이 표시한 완료 상태는 유지합니다.
- **수정안이 가리키는 발언:** 수정안에 연결된 발언이나 문장은 지우지 않습니다. 발언이 회의록에서 사라지면 VOID로 바꾸고 그 수정안을 OUTDATED로 바꿉니다.
- **권한:** 결정, 할 일, 영향은 근거 회의의 visibility를 따릅니다. 문서와 수정안은 문서와 근거 회의의 조건을 모두 만족해야 볼 수 있습니다.
- **인덱스:** tasks의 (assignee\_id, status, due\_date)는 내 할 일 조회용, decision\_events의 (decision\_item\_id, validity)는 유효한 결정 조회용입니다. 회의록 조각은 수가 적어 처음에는 색인 없이 모두 비교합니다.
