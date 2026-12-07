Welcome to the sample4 wiki!

## W1 리허설 시작 상태

기간: **2026-12-07~12-11 (KST)**. 아래는 착수 전 W1 리허설 이슈입니다. 다른 저장소의 완료 기록은 가져오지 않습니다.

| 주차 | 작업 | 이슈 |
|---|---|---|
| W1 | [W1] 게시판 데이터 모델·API 설계 | [#1](https://github.com/jhkzzang0503/sample4/issues/1) |
| W1 | [W1] 자체 로그인과 사용자 권한 구현 | [#2](https://github.com/jhkzzang0503/sample4/issues/2) |
| W1 | [W1] 재시작 후 게시글 보존 구현 | [#3](https://github.com/jhkzzang0503/sample4/issues/3) |

이슈마다 별도 worktree와 세션을 사용합니다. 첫 보고 뒤 진행 가능한 일은 계속하고 공유 계약은 메인에서 조율합니다.

## 2026-12-07 · 진행 순서와 확인 기준

1. [#1 설계](https://github.com/jhkzzang0503/sample4/issues/1)에서 모델·API·저장소 설정 계약과 담당 파일을 합의합니다.
2. [#2 로그인·권한](https://github.com/jhkzzang0503/sample4/issues/2)과 [#3 게시글 보존](https://github.com/jhkzzang0503/sample4/issues/3)은 각각 별도 세션으로 맡기고, 공유 계약에 의존하는 구현만 합의 이후 시작합니다.
3. 검증 결과는 이 저장소의 해당 이슈에 남깁니다. 정책 영향, 외부 의존성 변경, QA·운영 반영은 기존 확인 절차를 따릅니다.

| 확인할 것 | 기준 |
|---|---|
| 로그인·권한 | 로그인·로그아웃, 비로그인 쓰기 거부, 요청 값으로 권한 변경 불가 |
| 게시글 보존 | 같은 저장소 재시작 뒤 ID·내용 유지, 빈 저장소와 저장 실패 검증 |
