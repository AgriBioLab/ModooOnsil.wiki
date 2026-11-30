# 브랜치 · 커밋 · PR 규칙

## 1. 브랜치 전략

| 브랜치 | 용도 | 직접 push |
| :--- | :--- | :--- |
| `master` | 제출 · 시연용 완성본 | ❌ `dev`에서 PR로만 |
| `dev` | 팀원 작업을 합치는 기본 브랜치 | ❌ 작업 브랜치에서 PR로만 |
| `feat_SCRUM-<번호>-<요약>` | 화면 · 기능 구현 | ✅ |
| `fix_SCRUM-<번호>-<요약>` | 버그 · UI 이슈 수정 | ✅ |
| `docs_SCRUM-<번호>-<요약>` | 문서 작업 | ✅ |

### 브랜치 네이밍 규칙
- 최신 `origin/dev`에서 분기합니다.
- 슬래시(`/`) 대신 언더스코어(`_`)를 사용합니다.
- `UI` 같은 약어는 대문자를 유지합니다. (예: `feat_agricultureCaseUI`, `feat_compensationDetailUI`, `docs_teamGuide`)
- Jira 연동 시 티켓 키(`SCRUM-<번호>`)를 포함합니다. (예: `feat_SCRUM-160-auth-404`)

---

## 2. 커밋 규칙

형식: `<말머리>: <요약> (SCRUM-<번호>)`

| 말머리 | 언제 사용하나요 | 예시 |
| :--- | :--- | :--- |
| `feat` | 새 화면 · 기능 추가 | `feat: 보상·지원 상세 화면 추가 (SCRUM-110)` |
| `fix` | 버그 · 오타 · 잘못된 링크 수정 | `fix: 농산물 사건 목록 깨진 ul 태그 정리 (SCRUM-120)` |
| `design` | CSS · 화면 모양 변경 | `design: 검색조건 2열 배치 (SCRUM-135)` |
| `refactor` | 동작 · 모양은 그대로, 구조만 정리 | `refactor: 화면 공통 head 영역 분리 (SCRUM-177)` |
| `test` | 테스트 코드 추가 · 수정 | `test: 온실 서비스 단위 테스트 추가 (SCRUM-184)` |
| `docs` | 문서 · Wiki · README 수정 | `docs: 협업 규칙 문서 추가 (SCRUM-202)` |
| `chore` | 설정 · 라이브러리 변경 | `chore: .gitignore 추가 (SCRUM-101)` |
| `release` | 	운영 버전 출시 또는 버전·태그·변경 로그 정리 | `	release: 재배일지·온실 환경 이슈 개선 버전 출시 (SCRUM-219)` |
| `deploy` | 	자동 배포 워크플로·배포 스크립트·운영 서버 설정 변경 | `deploy: EC2 배포 헬스체크를 80번 포트로 변경 (SCRUM-xxx)` |

---

## 3. PR(Pull Request) 규칙

1. **Base 브랜치**: `dev`로 설정합니다.
2. **PR 제목**: Jira 티켓 키 `(SCRUM-xxx)`를 포함합니다.
3. **PR 템플릿**: 저장소의 `.github/PULL_REQUEST_TEMPLATE.md` 모든 섹션을 채웁니다.
   - `## 작업 내용`: 상단에 `> **핵심 요약**`을 두괄식으로 적고, `### 1. ...` 소제목으로 구조화합니다.
   - `## 확인 요청`: `### 1) 공통 파일 · 규약 영향 범위`, `### 2) 격리 · 후속 작업`으로 구분합니다.
   - 공통 파일(`common.css`, `common.js`, `app.js`, `header.html`, `sidebar.html`, `SecurityConfig.java`) 수정 시 영향 범위를 반드시 명시합니다.
4. **사전 검증**: 푸시 및 PR 생성 전 `.\gradlew.bat clean test` 전체 통과를 확인합니다.
5. **UI 변경 시**: 서버 실행 후 확인한 스크린샷 또는 GIF를 첨부합니다.
