## 1. 브랜치 명 convention

**branch 명** 
 `{your_position}/branch/{issue-number}-{feature-name}`

- position: BE, FE, DS
- 상세내용: 단계

`master`: 서비스 출시될 수 있는 **배포 가능한 상태의 완성본 **
- 코치님 리뷰

`develop`: **기능 개발**을 위한 브랜치 병합

- 모든 개발자 인원이 리뷰(추천),  MR(Merge Request)승인

 `features`:  기능 개발 및 수정

## 2. 커밋 메세지 컨벤션

[position] type:subject #이슈번호

- position: BE, FE, DS
- type
  - feat: 새로운 기능 추가
  - fix: 버그 수정
  - docs: 문서 수정
  - style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
  - refactor: 코드 리팩토링
  - test: 테스트 코드, 리팩토링 테스트 코드 추가
  - chore: 빌드 업무 수정, 패키지 매니지 수정
- subject
  - 50자 이하
  - 명령어 형태(현재시제)
e.g. [DS]feat: content based filtering modeling resolves#40

- 이슈 번호와 resolve,close, fix를 붙이면 자동으로 클로징 됨