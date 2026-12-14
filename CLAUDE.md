# 프로젝트 작업 지침: notion-blog-pipeline

## 프로젝트 개요
- 저장소: https://github.com/gilbert-kimbs/notion-blog-pipeline (공개 저장소)
- 목표: 노션 기록함에서 발행 준비가 끝난 글을 기술블로그에 자동으로 발행한다.
- 성공 기준: 노션에서 상태를 바꾸면 하루 안에 블로그에 글이 올라간다. 첫 글 3편을 이 파이프라인으로 발행한다.
- 예정 스택: Notion API, TypeScript, GitHub Actions, Astro (ADR-002에서 최종 결정)
- 아키텍처 초안: 노션 기록함 → Notion API → GitHub Actions → Markdown 변환 → 정적 사이트 빌드·배포 → 발행 링크를 노션에 다시 기록

## 역할 분담
- Linear: 실행 관리. 이슈 상태와 사이클의 기준은 Linear다. (워크스페이스 aws-fin-cloud, 팀 키 AWS)
- GitHub: 코드, PR, 배포
- 노션: 요구사항, ADR 요약, 테스트 시나리오, 회고 같은 SDLC 문서

## 이슈와 브랜치 규칙
- 모든 작업은 Linear 이슈 하나에 대응한다. 이슈 ID 형식은 `AWS-번호`다.
- 브랜치 이름: `kjisay/aws-<번호>-<짧은-영문-설명>`
  - 예: `kjisay/aws-2-blog-platform-adr`
  - 이슈 ID가 브랜치 이름에 들어가야 Linear와 자동으로 연결된다.
- 커밋 메시지: Conventional Commits 형식에 이슈 ID를 붙인다.
  - 예: `docs(adr): 블로그 플랫폼 비교표 추가 (AWS-2)`
  - 타입: feat, fix, docs, test, chore, refactor, ci
- PR 제목: `AWS-<번호> <작업 요약>`
- PR 본문에는 `Fixes AWS-<번호>`를 넣는다. 머지되면 Linear 이슈가 자동으로 Done이 된다.

## PR 흐름
1. main에서 이슈 브랜치를 만든다.
2. 작은 단위로 커밋한다.
3. PR을 연다. 이때 Linear 이슈가 자동으로 In Progress가 된다.
4. PR 본문에 무엇을, 왜 바꿨는지, 어떻게 확인했는지 적는다.
5. 머지하면 이슈가 Done이 된다. main에 직접 푸시하지 않는다.
6. PR을 열거나 머지하기 전에는 사용자에게 먼저 확인받는다.

## 설계 결정 기록 (ADR)
- 위치: `docs/adr/NNNN-<영문-제목>.md`
- 템플릿: `docs/adr/0000-template.md`를 복사해서 쓴다.
- 기술 선택처럼 되돌리기 어려운 결정은 코드보다 ADR을 먼저 쓴다.
- ADR을 추가하거나 상태를 바꾸면 README의 ADR 표도 같이 고친다.

## 보안 원칙
- 노션 통합 토큰 같은 비밀 값은 절대 커밋하지 않는다. GitHub Actions Secrets와 로컬 `.env`에만 둔다.
- `.env`는 `.gitignore`에 넣고, 대신 `.env.example`에 키 이름만 남긴다.
- 회사나 고객 정보는 다루지 않는다. 개인 학습 기록만 발행 대상이다.
- 공개 저장소이므로 커밋하기 전에 비밀 값이나 개인 정보가 섞이지 않았는지 확인한다.

## 작업 완료 기준 (Definition of Done)
- Linear 이슈의 완료 기준 체크리스트를 모두 만족한다.
- 결정한 것이 있으면 ADR에 남겼다.
- 코드 변경에는 테스트나 확인 방법이 있다.
- README가 실제 상태와 맞는다.

## 현재 사이클 (Cycle 1: 2026-12-21 ~ 2027-01-03)
| 이슈 | 작업 | 산출물 |
| --- | --- | --- |
| AWS-2 | 블로그 플랫폼 비교·결정 (velog / GitHub Pages / Oopy) | `docs/adr/0001-blog-platform.md` |
| AWS-3 | 발행 대상 조건과 수용 기준 확정 | 조건: 분류 = 글감, 채널에 블로그 포함, 상태 = 완료 |
| AWS-4 | 전체 아키텍처 설계 초안 | 구성도, 단계별 입력·출력·실패 처리 표, README 갱신 |
| AWS-5 | 정적 사이트 생성기 선택 (Astro / Hugo / Next.js) | `docs/adr/0002-static-site-generator.md`, AWS-2 결과가 GitHub Pages일 때만 진행 |

## 다음 작업
AWS-2부터 시작한다. `kjisay/aws-2-blog-platform-adr` 브랜치에서 `docs/adr/0000-template.md`를 바탕으로 `docs/adr/0001-blog-platform.md` 초안을 쓴다. 비교 기준은 자동 발행 가능 여부, 검색 노출, 비용, 유지보수 부담이다. 초안은 PR을 열기 전에 사용자에게 먼저 보여 준다.

사이클이 바뀌면 이 표와 "다음 작업"을 Linear 기준으로 갱신한다.
