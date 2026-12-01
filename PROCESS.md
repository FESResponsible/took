# tooK 제작 과정 (26-2 BM세션 책임팀)

매장 남는 공간에 짐을 맡기는 서비스 tooK의 MVP 사이트를 Cursor 클라우드 에이전트로 만들었습니다. 예약·결제는 페이크도어로 두었고, 파트너 신청은 구글 시트에 연동했으며, 유입은 GA4로 봤습니다.

## 결과물

| 구분 | 주소 | 저장소 |
|---|---|---|
| 서비스 사이트 | https://fesresponsible.github.io/took/ , https://took-storage.pages.dev/ | FESResponsible/took |
| 예전 주소 (리다이렉트) | https://fesresponsible.github.io/chaegim-site/ | FESResponsible/chaegim-site |
| 개발 원본 (비공개) | - | FESResponsible/chaegim-workspace |
| 파트너 제안서 | https://wjddnddl02-bot.github.io/took-proposal/ | wjddnddl02-bot/took-proposal |
| 링크 모음 | https://litt.ly/took_fes | - |

개발은 chaegim-workspace에서 하고, scripts/deploy-github-pages.sh로 dist 폴더만 took 저장소에 올려 배포했습니다.
chaegim-workspace의 main은 예전 상태이고, 최신 코드는 cursor/ga4-places-30-dc99 브랜치(PR #19)에 있습니다.

## 진행 순서

| 날짜 | 작업 | Cursor 대화 |
|---|---|---|
| 11/2 | 첫 버전(CHAEGIM) chaegim-site에 배포 | 로컬 |
| 11/3 | 클라우드 에이전트 개발 환경, 배포 연결 세팅 | 초기 제작 기록, 초기 설정 - 개발 환경, 초기 설정 - 배포 연결 |
| 11/3~4 | tooK로 이름 변경, 관광객용 문구, 보관 장소 479곳·지역 필터 (PR #14) | 이전 개발 기록 |
| 11/6 | 배포 저장소를 took으로 옮기고 chaegim-site는 리다이렉트 | Set up chaegim-site environment |
| 11/9 | 파트너 신청 폼 구글 시트 연동, GA4 ID 변경 | Partner application integration |
| 11/9 | 매장 찾기 지도를 카카오맵으로 변경 | 매장 찾기 카카오맵 |
| 11/13 | 최종 발표 | - |

디자인, 문구 수정은 Cursor 로컬 대화(공용 메인, 홈페이지 작업실, 공급자용 홈페이지 등)에서 했습니다.

## 막혔던 것들

### 배포했다는데 사이트가 안 바뀜 (403)
에이전트가 chaegim-site에 push할 때 `denied to cursor[bot]` 403이 났습니다. GitHub App 권한은 문제가 없었고, 클라우드 환경에 저장소가 chaegim-workspace 하나만 연결돼 있던 게 원인이었습니다. 이미 만든 환경에는 저장소를 추가할 수 없어서, 환경을 새로 만들면서 두 저장소를 같이 선택하고 다시 배포했습니다.
저장소를 여러 개 쓸 거면 환경 만들 때 처음부터 같이 묶어두는 게 좋습니다.

### rsync: command not found
클라우드 머신에 rsync가 없어서 배포 스크립트가 처음엔 항상 실패했습니다. rsync 설치 후 다시 돌리면 됩니다. 환경 설치 단계에 넣어두면 편합니다.

### 배포 직후 404
GitHub Pages 반영에 20초 정도 걸립니다. 바로 열면 404나 예전 화면이 나와도 조금 기다렸다 다시 보면 됩니다.

### 카카오맵이 로컬에서 안 뜸
카카오 지도는 등록한 도메인에서만 됩니다. localhost에서는 안 뜨니 배포된 주소에서 확인하거나 카카오 개발자 콘솔에 도메인을 추가해야 합니다.

### 에이전트끼리 같은 브랜치 수정
여러 에이전트를 동시에 돌리면 서로 덮어쓸 수 있어서, 지시할 때 작업 브랜치, 바꾸기 전 코드, "다른 에이전트가 작업 중이면 멈춰" 를 같이 적었습니다.

## 써보고 느낀 점

- 지시할 때 끝났다고 볼 기준(테스트 통과, 배포 주소에서 확인 등)을 같이 적어야 결과를 믿을 수 있었습니다.
- "실패하면 다른 방법 쓰지 말고 오류 그대로 보여줘"를 넣어두면 원인 찾기가 훨씬 빨랐습니다.
- 코드는 다른 AI로 먼저 짜고, Cursor에는 바꾸기 전/후를 주고 적용·검증만 시키는 게 제일 덜 꼬였습니다.
- GA4, 시트 연동처럼 숫자 볼 수 있는 건 MVP 초반에 붙여두는 게 발표 때 도움이 됐습니다.
- 대화 이름을 "툭 | ~"로 맞춰두니 나중에 찾기 편했습니다.
