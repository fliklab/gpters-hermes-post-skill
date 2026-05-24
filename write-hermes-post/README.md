# write-hermes-post

## 원본/참고 skill

- 원본 저장소: https://github.com/daht-mad/write-post

## 변경 요약

- 원본 `write-post` 흐름을 Hermes Agent 사례글 작성용으로 변형했습니다.
- Hermes 세션 기록, Telegram/gateway 대화, cron 출력, memory, skills, 프로젝트 파일, Git 기록을 근거로 사용합니다.
- 특정 주제나 폴더가 지정되지 않으면 최근 세션을 기준으로 주제 후보를 추천합니다.
- 사용자가 주제 후보를 컨펌하기 전에는 본문 작성으로 넘어가지 않습니다.
- 개인정보, API 키, 내부 경로, 민감한 대화는 공개 전에 점검합니다.
