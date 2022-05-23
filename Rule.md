## 협업 전략

1. https://github.com/nanjeong-owl/airbnb 를 각자 fork 해서 fork한 저장소에서 작업 후 nanjeong-owl/airbnb:dev 에 PR
2. nanjeong-owl/airbnb:dev 에서 codesquad-members-2022/airbnb:team-29 로 PR
3. codesquad-members-2022/airbnb:team-29 로 rebase

**브랜치 네이밍**

- dev
- {issue-number}-{issue-name} // GitHub 브랜치 자동완성 사용

[[GitHub] Git 브랜치의 종류 및 사용법 (5가지) - Heee's Development Blog](https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html)

## 커밋 템플릿

[#이슈 번호]커밋 타입: 커밋 제목

ex) [#1]feat: ㅇㅇ 기능 추가 

### 커밋 타입
|타입|설명|
|--|--|
|Feat|새 기능 추가|
|Fix| 버그 수정|
|Design| CSS 등 디자인 변경|
|Style| 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우|
|Refactor| 리팩토링|
|Comment| 주석 추가 및 변경|
|Docs| 문서 수정|
|Test| 테스트 추가, 테스트 리팩토링|
|Chore| 빌드 테스트 업데이트, 패키지 매니저를 설정(프로덕션 코드 변경 X)|
|Rename| 파일, 수정 수정하거나 옮기는 작업|
|Remove| 파일 삭제|