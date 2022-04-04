### 작업을 시작하기 전에

마일스톤 -> 깃 이슈 -> 브랜치 생성 -> Pull Request 추가로 작업을 진행

### 마일스톤

가장 먼저 작업을 시작하기 전에 마일스톤부터 생성
깃 이슈 추가 시에 마일스톤을 태그

### 깃 이슈 관리

브랜치를 생성하기 전에 먼저 Git Issue 에 작업사항을 올리기

예시)
```text
[FE/BE] 스프링 프로젝트 생성

구현/수정 사항에 대한 요약

- [X] 세부 구현 사항 1
- [ ] 세부 구현 사항 2
- [ ] 세부 구현 사항 3
- ...

+ Assignee : Miller/BC/Eden/J
+ Labels : feature/fix
+ Projects
+ Milestone
```

## 브랜치 규칙

feature 브랜치 생성 시 `feature/#{ISSUE_NUMBER}-FEATURE_NAME` 와 같이 브랜치를 생성  
예시) `feature/#1-spring_initializr`


### 프로젝트

Github 프로젝트에서 Github Issue/Pull Request 관리

### 위키

위키에 추가할 사항

- 브랜치 및 커밋 컨벤션 양식
- 데일리 스크럼/회의록
  - 노션에 한꺼번에 작성하고 위키에 복사하기
- 각 주차별 회고
- API 문서
- 프로젝트 산출물


## 커밋 규칙

아래 링크의 컨벤션에 따라 커밋 메시지를 작성

<http://karma-runner.github.io/5.0/dev/git-commit-msg.html>

```text
feat: spring initializr 추가

(body 는 작업 내에 세부 구현 사항이 있는 경우에만 작성)
- 세부 구현사항 1
- 세부 구현사항 2
- 세부 구현사항 3

...

(footer 는 작성하지 않음)
```

### 타입 구분

위 링크의 컨벤션에 따라 작업사항을 아래와 같이 구분

- feat (new feature for the user, not a new feature for build script)
- fix (bug fix for the user, not a fix to a build script)
- docs (changes to the documentation)
- style (formatting, missing semi colons, etc; no production code change)
- refactor (refactoring production code, eg. renaming a variable)
- test (adding missing tests, refactoring tests; no production code change)
- chore (fix typo; updating grunt tasks etc; no production code change)
