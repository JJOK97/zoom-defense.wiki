#### 브랜치 생성 및 종료
1. 브랜치 생성
2. 작업 완료 후 PR 생성
3. 리뷰 후 Merge ( 관리자 )
4. 브랜치 삭제

<br>

#### 브랜치 구조

main(master) - develop - feature 브랜치 전략을 사용합니다.

```
main(master)
    └── develop
         ├── feature/login
         ├── feature/signup
         └── feature/my-page

```

<br>


#### 브랜치 네이밍

기본형식: `{타입}/{기능명}`

```
feature/login
hotfix/password-bug

```

<br>

#### 브랜치 종류

- `main`: 배포 가능한 상태의 결과물
- `develop`: 다음 배포를 위한 개발 진행
- `feature/{기능명}`: 기능 개발
- `hotfix/{버그명}`: 긴급 버그 수정