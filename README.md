# gpters-hermes-post-skill

Hermes Agent에서 **GPTERS 스타일의 한국어 Hermes 실습/사례글**을 작성할 때 사용하는 배포용 skill입니다.

이 저장소는 기존 글쓰기용 skill을 그대로 배포하기보다, Hermes Agent의 실제 사용 방식에 맞게 수정한 버전입니다. 특히 Hermes의 `session_search`, `memory`, `skills`, `cron`, gateway/Telegram 대화, 파일·Git 기록 같은 근거를 활용해 사례글을 쓰도록 정리했습니다.

## 배포 목적

기존 스킬은 일반적인 글쓰기·개발 회고에는 쓸 수 있었지만, Hermes Agent에 특화된 사례글 작성에는 부족한 부분이 있었습니다.

이 버전은 아래 목적에 맞게 수정했습니다.

- Hermes Agent 사용 경험을 GPTERS에 올릴 수 있는 한국어 사례글로 정리
- 단순 홍보글이 아니라 실제 활동 로그와 도구 사용 근거 기반으로 작성
- `DEVLOG_HERMES.md` → 사용자 인터뷰 → 제목 선택 → 최종 글 초안 순서로 진행
- 개인정보, API 키, 내부 경로, 과장된 수치가 공개 글에 섞이지 않도록 점검
- 프로젝트 폴더가 없는 Telegram/cron/memory 기반 사례도 다룰 수 있도록 범위 확장

## 포함 파일

- `SKILL.md`
  - Hermes skill 본문입니다.
  - GPTERS 사례글 작성 워크플로우, DEVLOG 양식, 인터뷰 질문, 글 구조, 검증 체크리스트가 들어 있습니다.
- `references/topic-selection-and-folder-scope.md`
  - 주제 후보를 먼저 제안하고 사용자 컨펌을 받는 규칙
  - 프로젝트 폴더가 필요한 경우/필요 없는 경우
  - 최근 Hermes 세션 기반으로 주제를 고르는 기준

## 설치 방법 1: Hermes CLI 명령어로 설치

Hermes Agent가 설치되어 있다면 아래 명령어로 바로 설치할 수 있습니다.

```bash
hermes skills install https://raw.githubusercontent.com/fliklab/gpters-hermes-post-skill/main/SKILL.md
```

설치 후 확인:

```bash
hermes skills list | grep write-hermes-post
```

CLI에서 바로 로드해서 쓰려면:

```bash
hermes -s write-hermes-post
```

또는 대화 중:

```text
/skill write-hermes-post
```

## 설치 방법 2: 자연어로 설치 요청하기

Hermes에게 자연어로 이렇게 요청해도 됩니다.

```text
이 GitHub URL의 Hermes skill을 설치해줘:
https://github.com/fliklab/gpters-hermes-post-skill
```

또는 더 직접적으로:

```text
https://raw.githubusercontent.com/fliklab/gpters-hermes-post-skill/main/SKILL.md 이 스킬을 설치해줘.
```

Hermes가 `hermes skills install ...` 명령을 실행하거나, 필요한 경우 `~/.hermes/skills/` 아래에 skill 파일을 복사해 설치할 수 있습니다.

## 수동 설치 방법

직접 파일을 복사해서 설치할 수도 있습니다.

```bash
mkdir -p ~/.hermes/skills/productivity/write-hermes-post/references
curl -L https://raw.githubusercontent.com/fliklab/gpters-hermes-post-skill/main/SKILL.md   -o ~/.hermes/skills/productivity/write-hermes-post/SKILL.md
curl -L https://raw.githubusercontent.com/fliklab/gpters-hermes-post-skill/main/references/topic-selection-and-folder-scope.md   -o ~/.hermes/skills/productivity/write-hermes-post/references/topic-selection-and-folder-scope.md
```

설치 후 새 세션을 시작하거나, 대화 중이라면 skills reload가 가능한 환경에서 다시 로드하세요.

```text
/reload-skills
/skill write-hermes-post
```

## Skill 본문 확인

로컬 설치 후 본문 파일은 보통 아래 경로에 있습니다.

```text
~/.hermes/skills/productivity/write-hermes-post/SKILL.md
```

이 저장소에서 직접 확인하려면:

- Skill 본문: [`SKILL.md`](./SKILL.md)
- Reference 문서: [`references/topic-selection-and-folder-scope.md`](./references/topic-selection-and-folder-scope.md)

명령어로 확인:

```bash
sed -n '1,120p' ~/.hermes/skills/productivity/write-hermes-post/SKILL.md
```

Hermes 내부에서 확인:

```text
write-hermes-post 스킬 본문을 보여줘.
```

또는:

```text
/skill write-hermes-post
```

## 사용 예시

설치 후 Hermes에게 이렇게 요청할 수 있습니다.

```text
write-hermes-post 스킬을 사용해서 최근 Hermes 사용 경험을 GPTERS 사례글로 정리해줘.
먼저 주제 후보 3~5개를 추천하고, 내가 고르면 DEVLOG부터 작성해줘.
```

또는 특정 주제가 이미 있다면:

```text
Hermes를 Telegram AI 매니저처럼 사용한 경험을 GPTERS 사례글로 쓰고 싶어.
write-hermes-post 스킬 기준으로 DEVLOG를 먼저 만들어줘.
```

## 주요 워크플로우

1. 사례글 주제 후보 3~5개 제시
2. 사용자의 주제 컨펌
3. 공개 범위와 개인정보 기준 확인
4. Hermes 활동 로그 수집
   - `session_search`
   - 현재 대화
   - cron 출력
   - skill/memory
   - 파일/Git 기록
5. `DEVLOG_HERMES.md` 작성
6. 사실관계와 공개 가능 범위 확인
7. 사용자 인터뷰
8. 제목 후보 제안
9. GPTERS 스타일 사례글 초안 작성
10. 이미지/스크린샷 추천과 개인정보 점검

## 주의사항

- 확인되지 않은 수치나 성과를 만들어내지 않습니다.
- API 키, 토큰, chat ID, 전화번호, 내부 경로 등 민감한 정보는 공개 글에 넣지 않습니다.
- 코칭/건강/개인 생산성 사례는 세부 민감 정보를 일반화합니다.
- 프로젝트 폴더가 없는 사례도 다룰 수 있지만, “파일을 수정했다”, “테스트를 실행했다”, “PR을 만들었다” 같은 주장은 반드시 실제 파일/Git 기록으로 확인해야 합니다.

## 원본 skill 이름

설치되는 skill 이름은 `write-hermes-post`입니다.

```yaml
name: write-hermes-post
```

저장소 이름은 배포 목적을 명확히 하기 위해 `gpters-hermes-post-skill`로 만들었습니다.

## License

MIT
