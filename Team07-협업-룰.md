## Branch Rules
rebase 받는 브랜치는 `main`으로 한다.
```
branch 만들 때  team7 > dev > be/dev
                               > be/feature/aaa
                               > be/feature/bbb
                           > fe/dev 
                               > fe/feature/aaa
                               > fe/feature/bbb
                           > ios/dev 
                               > ios/feature/aaa
                               > ios/feature/bbb

```

## Commit Message Rules

* feat    : 기능 (새로운 기능)
* fix     : 버그 (버그 수정)
* refactor: 리팩토링(변수명 변경, 구조 변경 등)
* style   : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
* docs    : 문서 (문서 추가, 수정, 삭제)
* test    : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
* chore   : 기타 변경사항 (빌드 스크립트 수정 등)

## Project, Issues
- Project : BE, FE, iOS 별로 하나씩 만들어 사용 (필요시 추가적으로 만들어서 사용해도 좋아요)
- Issues : `[BE]`, `[FE]`, `[iOS]` 를 제목 앞에 붙여서 자유롭게 생성


## Milestones, Label
- Milestones : 이슈들의 목차 느낌으로 만들어 사용
  - 기획서의 기능 하나 = 마일스톤 하나 로 만들어 볼까요?
- Label : BE, FE, iOS 별로 하나씩 만들어 사용