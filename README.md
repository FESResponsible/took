# tooK — 짐은 툭, 여행은 쭉

FES 26-2 BM세션 **책임팀**의 짐 보관 서비스 MVP입니다.
매장의 남는 공간에 여행객과 쇼핑객의 짐을 맡기고, 같은 구역의 제휴 매장 쿠폰으로 사장님에게 추가 유입을 만들어주는 모델입니다.

- 사이트: https://fesresponsible.github.io/took/ (미러: https://took-storage.pages.dev/)
- 파트너 제안서: https://wjddnddl02-bot.github.io/took-proposal/
- 링크 모음: https://litt.ly/took_fes

**작동 범위:** 예약과 결제는 데모(페이크도어)로, 실제로 접수되지 않습니다. 파트너 신청 폼은 구글 시트로 실제 전송됩니다. 유입은 GA4로 측정했습니다.

## 이 저장소

GitHub Pages 공개용이라 **사이트 배포 파일만** 들어 있습니다. 개발 원본은 비공개 저장소 `FESResponsible/chaegim-workspace`에 있고, 배포 스크립트가 `dist/`만 이곳으로 복사합니다.

## 제작 과정

Cursor 클라우드 에이전트로 만든 과정, 시행착오, 후배 기수를 위한 팁은 **[PROCESS.md](./PROCESS.md)**에 정리했습니다.
