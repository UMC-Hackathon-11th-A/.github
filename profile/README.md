# 버드나무

버드나무는 일상 속 양자택일 고민을 재판으로 올리고, 서로 다른 선택에 담긴 이유를 나누는 토론 커뮤니티입니다. 가천대 UMC 11기 장기해커톤 A팀의 도파민 재판소 프로젝트로 만들었습니다.

<!-- 대표 이미지를 이 위치에 추가합니다. -->

**[서비스 이용하기](https://birdnamu.vercel.app/)** · [배포 API 문서](https://api.umc-dopamine-a.p-e.kr/swagger-ui/index.html) · [데이터베이스 설계](https://www.erdcloud.com/d/hNtFEFLEezb24um7D)

## 주요 기능

| 기능 | 할 수 있는 일 |
| --- | --- |
| 재판 둘러보기 | 홈의 인기 게시물이나 카테고리에서 재판을 찾고, 제목으로 검색합니다. |
| 재판 열기와 투표 | 선택지 두 개로 재판을 만들고 한 표를 던집니다. 투표하면 판세와 의견을 볼 수 있습니다. |
| 숏폼 | 좌우로 카드를 넘기며 아직 투표하지 않은 재판을 탐색합니다. 모두 투표하면 이전 재판을 다시 볼 수 있습니다. |
| 의견과 공감 | 내가 고른 선택지와 함께 의견을 남기고, 댓글에 답글을 달거나 공감합니다. |
| 마이페이지 | 내가 쓴 글과 댓글, 좋아요한 의견, 투표 이력을 확인합니다. 참여로 얻은 칭호를 대표 칭호로 설정할 수 있습니다. |

## 저장소와 기술 스택

| 저장소 | 역할 | 기술 |
| --- | --- | --- |
| [web](https://github.com/UMC-Hackathon-11th-A/web) | 모바일·데스크톱 웹 | React, TypeScript, Vite, Tailwind CSS, Vercel |
| [server](https://github.com/UMC-Hackathon-11th-A/server) | 인증, 재판·투표·의견, 숏폼·칭호 API | Java 21, Spring Boot, Spring Data JPA, MySQL, Swagger |
| [infra](https://github.com/UMC-Hackathon-11th-A/infra) | 빌드와 백엔드 배포 | GitHub Actions, Docker, GHCR, Nginx, AWS EC2·RDS |

## 데이터베이스 설계

<!-- ERD 이미지를 이 위치에 추가합니다. -->

[ERD Cloud에서 보기](https://www.erdcloud.com/d/hNtFEFLEezb24um7D)

## 개발팀

| 팀원 | 담당 기능 | GitHub |
| --- | --- | --- |
| 제온 · 조현준 | 인증, 계정, 앱 설정 | [mimeworld](https://github.com/mimeworld) |
| 욱 · 김선욱 | 재판 등록, 카테고리, 게시판, 검색 | [0514swkim-web](https://github.com/0514swkim-web) |
| 제니 · 안제민 | 재판 상세, 투표, 회원 정보 | [leeeul033](https://github.com/leeeul033) |
| 국 · 국승민 | 의견, 답글, 공감 | [SeungminKook](https://github.com/SeungminKook) |
| 레드 · 최준혁 | 홈, 숏폼, 마이페이지, 레벨·칭호 | [junhyeok020630](https://github.com/junhyeok020630) |

## 개발과 기여

- 실행 방법은 [웹 README](https://github.com/UMC-Hackathon-11th-A/web/blob/develop/README.md)와 [백엔드 README](https://github.com/UMC-Hackathon-11th-A/server/blob/develop/README.md)에서 확인할 수 있습니다.
- 기여 시 [웹 협업 규칙](https://github.com/UMC-Hackathon-11th-A/web/blob/develop/CONTRIBUTING.md)과 [백엔드 협업 규칙](https://github.com/UMC-Hackathon-11th-A/server/blob/develop/CONTRIBUTING.md)을 참고합니다.
