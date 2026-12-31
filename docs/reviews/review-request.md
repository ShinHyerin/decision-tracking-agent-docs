# 외부 검토 요청문

외부 AI에게 검토를 맡길 때 아래 글을 붙여 넣습니다. 마지막 줄의 ‘이번에 볼 것’만 바꿉니다.

```text
https://github.com/ShinHyerin/decision-tracking-agent-docs 저장소의 기획을 검토해 줘.

먼저 README.md를 읽고, docs/v3의 문서 5개를 기준으로 판단해 줘.
docs/decisions.md는 v3를 보완해 이미 정한 규칙이야.
docs/archive, docs/proposal.md, docs/reviews/design-review.md는 지난 기록이니 현재 설계로 보지 마.

지킬 것
- v3의 범위 안에서만 봐 줘. 새 기능이나 기술을 제안하지 마.
- 개발은 7일, 최대 35시간이고 OpenAI 비용은 10달러까지야.
- 프로젝트 B의 정답에 맞춰 규칙을 바꾸자고 하지 마.
- 실제 오류와 단순한 개선 제안을 구분해 줘.
- 파일을 열지 못했거나 확인하지 못한 것은 추측하지 말고 그렇게 말해 줘.

답변 형식
| 번호 | 문제 | 파일과 위치 | v3 근거 | 실제 오류인지 개선인지 | 고칠 방법 | 우선순위 |

이번에 볼 것: 여기에 적기
```

## ‘이번에 볼 것’의 예

| 볼 것 | 적을 말 |
| --- | --- |
| 회의록 | docs/evaluation/meetings-b.md가 실제 IT 회사의 회의록처럼 자연스러운지, answer-key.md의 ‘발언 B’와 뜻이 맞는지 |
| 질문과 정답 | answer-key.md의 ‘평가 질문’과 ‘채점 요소’가 회의록과 맞는지, 볼 수 없는 내용이 답에 있는지 |
| 규칙 | docs/decisions.md의 해석이 v3의 규칙과 부딪치지 않는지 |
| 개발 계획 | docs/dev-plan.md의 일정과 시험이 v3의 요구사항을 빠뜨리지 않았는지 |
