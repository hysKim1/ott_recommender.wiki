## 1. 브랜치 명 convention

**branch 명** 

 `{your_position}-{branch name}`

**position** 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/310d1568-078a-4ab1-99d7-1b70ead94f44/Untitled.png)

**브랜치 명**

`master`: 서비스 출시될 수 있는 **배포 가능한 상태의 완성본 **
- 코치님 리뷰

`develop`: **기능 개발**을 위한 브랜치 병합

- 모든 개발자 인원이 리뷰(추천),  MR(Merge Request)승인

 `features`:  기능 개발 및 수정

## 2. 커밋 메세지 컨벤션

[position] 카테고리-상세내용 #이슈번호

- position: BE, FE, DS
- 상세내용: fix, refactor, test, feat

e.g. [DS]feat-content based filtering modeling #40 closed

- 이슈변호와 closed, fixed를 붙이면 자동으로 클로징 됨
