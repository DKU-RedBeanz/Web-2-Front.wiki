# 작업 및 코드 리뷰 절차

**스프린트 → 이슈 → 담당자·완료 기준 → 브랜치 → PR → 리뷰 → 머지 → 회고**

처음부터 모든 용어를 외울 필요는 없습니다. 막히면 하려던 일·시도한 방법·오류 메시지를 알려주세요. AI를 활용해도 되며, 결과는 직접 실행하고 모르는 부분은 질문합니다.

## 1. 이번에 함께 할 일을 확인해요 — 스프린트

[Sprint 1](https://github.com/DKU-RedBeanz/Web-2-Front/wiki/Sprint-1)은 2026-09-23(수)까지 와이어프레임과 페이지 이동 구조를 준비하는 작업 묶음입니다.

## 2. 작은 할 일을 확인해요 — 이슈

이슈는 해야 할 일과 완료 기준을 적는 카드입니다. [와이어프레임 (#1)](https://github.com/DKU-RedBeanz/Web-2-Front/issues/1)과 [페이지 뼈대 (#2)](https://github.com/DKU-RedBeanz/Web-2-Front/issues/2)의 작업 범위를 읽고 질문을 남깁니다.

## 3. 담당자와 완료 기준을 확인해요

담당자는 조예찬님입니다. 완성된 디자인보다 화면 배치·이동 관계를 설명하고, URL에 맞는 제목·설명·버튼이 동작하는지 확인합니다. 실제 GitHub Assignee는 계정 확인 후 멘토가 지정합니다.

## 4. 내 작업 공간을 만들어요 — 브랜치·커밋·Push

브랜치는 작업을 나누는 공간, 커밋은 변경 기록, Push는 GitHub로 그 기록을 올리는 일입니다. `dev`는 2026-09-23에 생성되었으며, 아래 예시처럼 최신 `dev`에서 작업 브랜치를 만듭니다. 저장소 접근 권한과 Git 인증은 먼저 준비합니다.

```bash
git clone https://github.com/DKU-RedBeanz/Web-2-Front.git
cd Web-2-Front
git fetch origin
git switch --track origin/dev
git switch -c config/2-route-skeleton
```

이미 로컬 dev가 있다면 변경을 안전하게 보관한 뒤 `git switch dev`, `git pull --ff-only origin dev`로 최신 상태를 받고 작업 브랜치를 만듭니다.

```bash
git status
git diff
# <변경파일>은 실제 파일 경로로 바꿉니다.
git add <변경파일>
git diff --cached
git commit -m "config: 페이지 라우팅 구성"
git push -u origin config/2-route-skeleton
```

개인 설정·비밀값·node_modules·빌드 산출물은 올리지 않습니다. lockfile은 포함합니다.

## 5. 검토를 요청해요 — PR

PR은 작업 내용을 함께 확인하고 팀 코드에 합치기 위한 요청입니다. 일반 개발 PR은 base `dev`, compare 본인 작업 브랜치로 선택합니다. `dev` 생성 전 초기 문서 PR은 `main`을 대상으로 처리했습니다.

- 제목은 `type: 작업 내용 (#이슈번호)`로 작성합니다.
- 본문에 `Related to #2`처럼 실제 이슈를 연결하고 변경 요약·확인 방법과 결과·질문을 적습니다.
- 코드 작업은 설치·실행·빌드 결과, URL별 화면과 이동 확인 결과를 첨부합니다.
- 멘토를 Reviewer로 지정하고 중간 검토가 필요하면 Draft PR을 사용합니다.
- 와이어프레임만 공유할 경우 이슈에 이미지·문서 링크를 남겨도 됩니다.

[Issue 템플릿](https://github.com/DKU-RedBeanz/Web-2-Front/blob/691672212169b05279c0a9ad6bbd11a91e6e8095/.github/ISSUE_TEMPLATE/task.md) · [PR 템플릿](https://github.com/DKU-RedBeanz/Web-2-Front/blob/691672212169b05279c0a9ad6bbd11a91e6e8095/.github/pull_request_template.md)

템플릿은 2026-09-23 `main`에 병합된 [초기 문서 PR #3](https://github.com/DKU-RedBeanz/Web-2-Front/pull/3)에 포함되어 있습니다. 위 링크는 초기 문서 커밋을 가리키며, GitHub의 새 이슈·PR 화면에 적용되어 있습니다.

## 6. 의견을 반영해요 — 리뷰

리뷰는 코드를 함께 이해하고 개선하는 과정입니다. 같은 브랜치에서 수정·커밋·Push하면 기존 PR에 반영됩니다. 수정한 내용을 설명하고 재리뷰를 요청합니다. 승인 후 코드 변경 커밋을 Push하면 기존 승인이 해제되므로, 멘토에게 재리뷰를 요청하고 다시 승인받습니다. 이해되지 않는 의견은 다시 질문해도 됩니다.

## 7. 확인한 작업을 합쳐요 — 머지

2026-09-23부터 멘토가 완료 기준과 리뷰 반영 여부를 확인하고 승인하면, **PR 작성자가** 작업 브랜치를 `dev`에 **Squash and merge**합니다. `dev`에서 `main`으로 반영할 때는 기존대로 **Create a merge commit**을 사용합니다. 병합된 작업 브랜치는 재사용하지 않고 다음 이슈에서 새로 만듭니다. 이슈 종료도 실제 완료 기준 충족 후 진행합니다.

[활성 보호 규칙](https://github.com/DKU-RedBeanz/Web-2-Front/rules/23856570)은 `main`·`dev` 반영에 PR과 리뷰 승인 1명 이상을 요구하며 관리자 우회를 허용하지 않습니다. 멘토에게 승인받는 것은 팀 운영 규칙입니다.

충돌이 나면 `git status`와 오류를 공유하고 멘토와 해결합니다. `main`·`dev`에는 직접 Push하거나 강제 Push하지 않고 PR로 반영합니다. 개인 브랜치의 rebase가 익숙하지 않으면 먼저 도움을 요청합니다.

## 8. 결과와 어려웠던 점을 나눠요 — 회고

실행 화면·와이어프레임을 보여주며 만든 내용, 어려웠던 점, 다음에 개선할 점을 공유합니다. 일정이 빠듯하면 미리 알려 범위를 조정합니다.

[Git 컨벤션](https://github.com/DKU-RedBeanz/Web-2-Front/wiki/Git-Convention) · [Process](https://github.com/DKU-RedBeanz/Web-2-Front/wiki/Assignments) · [Home](https://github.com/DKU-RedBeanz/Web-2-Front/wiki/Home)
