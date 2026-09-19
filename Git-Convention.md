# Git 컨벤션

## 브랜치와 병합

| 브랜치 | 용도 | 병합 방법 |
|---|---|---|
| `main` | 검증된 코드·발표·릴리스 | `dev → main`: Create a merge commit |
| `dev` | 팀 개발 코드 통합 | 작업 브랜치 → `dev`: Squash and merge |
| 작업 브랜치 | 이슈별 작업 | `type/이슈번호-짧은-영문설명` |

예: `config/2-route-skeleton`, `feat/12-restaurant-list`. 번호는 설명용이며 실제 이슈 번호로 바꿉니다.

- `main`·`dev`에 직접 Push하지 않고 PR로 반영합니다.
- 멘토가 리뷰·완료 조건을 확인한 뒤 병합합니다.
- Squash 커밋 제목은 PR 제목 규칙에 맞춥니다.
- 병합한 작업 브랜치는 다음 작업에 재사용하지 않습니다.
- `dev` 생성 전 문서 정리 작업은 `main` 대상 PR로 처리합니다.

## 제목 규칙

| 종류 | 형식 | 예시 |
|---|---|---|
| Issue | `[type] 작업 제목` | `[config] React Router 페이지 뼈대 구성` |
| Commit | `type: 작업 내용` | `config: 페이지 라우팅 구성` |
| PR | `type: 작업 내용 (#이슈번호)` | `config: 페이지 라우팅 구성 (#2)` |

한글을 사용해도 됩니다. 커밋 제목은 변경 내용을 간결하게 작성하고 끝 마침표를 생략합니다. 이유·배경이 필요하면 빈 줄 뒤 본문에 작성합니다. 관련 이슈가 없으면 임의 번호를 넣지 않습니다.

| 타입 | 용도 |
|---|---|
| feat | 기능 추가 |
| fix | 오류 수정 |
| docs | 문서 |
| config | 환경·설정 |
| refactor | 동작을 유지하는 구조 개선 |
| test | 테스트 추가·수정 |
| style | 포맷·정렬 |
| chore | 기타 유지보수 |

## 운영 규칙과 실제 설정 상태

2026-09-19 프론트 문서 준비 시 확인한 상태입니다.

| 항목 | 확인 상태 |
|---|---|
| `main` | 존재 |
| `dev` | 아직 없음 — 멘토 생성 예정 |
| `main` 보호 | protected=false |
| 저장소 ruleset | 등록된 항목 없음 |
| GitHub Actions workflow | 저장소에 워크플로 파일 없음 |

위 리뷰·병합 규칙은 팀 운영 규칙이며 아직 GitHub에서 자동 강제되는 상태가 아닙니다. CI·브랜치 보호 구성은 [TO-DO](https://github.com/DKU-RedBeanz/Web-2-Front/wiki/TODO)에서 별도로 관리합니다.

참고: [News Summary 협업 컨벤션](https://github.com/OpenSource-Team1/News-Summary-Helper/wiki/1.-Convention). 브랜치 표기는 `dev`로, 제목의 번호는 이슈 번호로 통일했습니다.

[실제 작업 순서](https://github.com/DKU-RedBeanz/Web-2-Front/wiki/Work-and-Review)

---

[Home — 시작하기](https://github.com/DKU-RedBeanz/Web-2-Front/wiki/Home)
