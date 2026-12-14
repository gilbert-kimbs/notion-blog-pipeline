# AGENTS.md

AI 코딩 에이전트(Codex 등)용 작업 지침이다. 내용은 `CLAUDE.md`와 같다.


> 이 파일(`CLAUDE.md`)과 `AGENTS.md`는 같은 내용을 담는다. 한쪽을 고치면 다른 쪽도 같이 고친다.

## 프로젝트 개요
- 저장소: https://github.com/gilbert-kimbs/notion-blog-pipeline (공개 저장소)
- 성격: **학습·실습용 저장소**다. 실습은 주로 Codex로 진행하고, Claude Code는 환경 세팅과 검토를 맡는다.
- 목표: 노션 기록함에서 발행 준비가 끝난 글을 기술블로그에 자동으로 발행한다.
- 성공 기준: 노션에서 상태를 바꾸면 하루 안에 블로그에 글이 올라간다. 첫 글 3편을 이 파이프라인으로 발행한다.
- 예정 스택: Notion API, TypeScript, GitHub Actions, Astro (ADR-002에서 최종 결정)
- 아키텍처 초안: 노션 기록함 → Notion API → GitHub Actions → Markdown 변환 → 정적 사이트 빌드·배포 → 발행 링크를 노션에 다시 기록

## 역할 분담
- GitHub: 코드, PR, 배포
- 노션: 요구사항, ADR 요약, 테스트 시나리오, 회고 같은 SDLC 문서
- Linear: **쓰지 않아도 된다.** 실습 과제 번호(`AWS-번호`)는 아래 "실습 과제" 표의 이름표로만 쓴다. Linear와 연결하고 싶을 때만 아래 "Linear를 쓸 때" 규칙을 따른다.

## 브랜치·커밋·PR 규칙
- 작업 하나 = 브랜치 하나. main에서 만든다.
- 브랜치 이름: `<type>/<짧은-영문-설명>`
  - 예: `docs/blog-platform-adr`, `feat/notion-fetch`, `chore/codex-practice-setup`
- 커밋 메시지: Conventional Commits 형식. 실습 과제 번호가 있으면 끝에 붙인다.
  - 예: `docs(adr): 블로그 플랫폼 비교표 추가 (AWS-2)`
  - 타입: feat, fix, docs, test, chore, refactor, ci
- PR 제목: 작업 요약. 실습 과제 번호가 있으면 앞에 붙인다. 예: `AWS-2 블로그 플랫폼 ADR 초안`
- PR 본문에는 무엇을, 왜 바꿨는지, 어떻게 확인했는지 적는다.

### Linear를 쓸 때 (선택)
- 브랜치 이름을 `kjisay/aws-<번호>-<짧은-영문-설명>`으로 한다. 이슈 ID가 브랜치 이름에 들어가야 Linear와 자동으로 연결된다.
- PR 본문에 `Fixes AWS-<번호>`를 넣는다. 머지되면 Linear 이슈가 자동으로 Done이 된다.

## PR 흐름
1. main에서 작업 브랜치를 만든다.
2. 작은 단위로 커밋한다.
3. push하고 PR을 연다.
4. 머지한다. main에 직접 푸시하지 않는다.
5. push, PR 열기, 머지 전에는 사용자에게 먼저 확인받는다.

## 설계 결정 기록 (ADR)
- 위치: `docs/adr/NNNN-<영문-제목>.md`
- 템플릿: `docs/adr/0000-template.md`를 복사해서 쓴다.
- 기술 선택처럼 되돌리기 어려운 결정은 코드보다 ADR을 먼저 쓴다.
- ADR을 추가하거나 상태를 바꾸면 README의 ADR 표도 같이 고친다.

## 보안 원칙
- 노션 통합 토큰 같은 비밀 값은 절대 커밋하지 않는다. GitHub Actions Secrets와 로컬 `.env`에만 둔다.
- `.env`는 `.gitignore`에 넣고, 대신 `.env.example`에 키 이름만 남긴다. 새 환경변수를 추가하면 `.env.example`에 이름만 추가한다.
- AI 에이전트는 실제 값이 든 파일(`.env`, `.env.*` 중 example이 아닌 것, `secrets/`, `*.pem`, `*.key`)을 읽거나 출력하지 않는다. 필요한 것은 변수 이름이고 `.env.example`에서 확인한다.
- 키가 필요하면 채팅으로 받지 않는다. 사용자가 `.env`에 직접 넣게 한다.
- 회사나 고객 정보는 다루지 않는다. 개인 학습 기록만 발행 대상이다.
- 공개 저장소이므로 커밋하기 전에 `git status`로 올라갈 파일을 확인하고, 비밀 값이나 개인 정보가 섞이지 않았는지 본다.
- 키가 유출되면 커밋을 지우기 전에 먼저 키를 재발급·폐기한다.

## AI 에이전트 협업 규칙
- 대화가 아니라 파일이 기준이다. 결정은 ADR, 작업 상태는 이 파일의 "실습 과제" 표와 "다음 작업"에 남긴다.
- 같은 브랜치·같은 파일을 두 도구(Codex, Claude Code)가 동시에 고치지 않는다.
- 한 도구가 만든 변경은 다른 도구나 사람이 검토한다.
- 되돌리기 어려운 작업(파일·브랜치 삭제, `push --force`, `reset --hard`)은 사용자 승인을 받은 뒤 한다.
- AI가 만든 숫자·사실(가격, API 지원 여부 등)은 출처를 함께 적고, 결정 전에 원본으로 다시 확인한다.

## 작업 완료 기준 (Definition of Done)
- 실습 과제의 산출물이 표에 적힌 위치에 있다.
- 결정한 것이 있으면 ADR에 남겼다.
- 코드 변경에는 테스트나 확인 방법이 있다.
- README가 실제 상태와 맞는다.

## 실습 과제 (Cycle 1: 2026-12-21 ~ 2027-01-03)
| 번호 | 작업 | 산출물 |
| --- | --- | --- |
| AWS-2 | 블로그 플랫폼 비교·결정 (velog / GitHub Pages / Oopy) | `docs/adr/0001-blog-platform.md` |
| AWS-3 | 발행 대상 조건과 수용 기준 확정 | 조건: 분류 = 글감, 채널에 블로그 포함, 상태 = 완료 |
| AWS-4 | 전체 아키텍처 설계 초안 | 구성도, 단계별 입력·출력·실패 처리 표, README 갱신 |
| AWS-5 | 정적 사이트 생성기 선택 (Astro / Hugo / Next.js) | `docs/adr/0002-static-site-generator.md`, AWS-2 결과가 GitHub Pages일 때만 진행 |

## 다음 작업
AWS-2부터 시작한다. `docs/blog-platform-adr` 브랜치에서 `docs/adr/0000-template.md`를 바탕으로 `docs/adr/0001-blog-platform.md` 초안을 쓴다. 비교 기준은 자동 발행 가능 여부, 검색 노출, 비용, 유지보수 부담이다. 초안은 PR을 열기 전에 사용자에게 먼저 보여 준다.

과제를 끝내면 이 표와 "다음 작업"을 갱신한다.
