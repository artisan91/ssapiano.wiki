# Welcome to the Git wiki!

참고: https://cjh5414.github.io/get-git-remote-branch/

## 리모트 레포지토리에만 존재하는 브랜치를 로컬에 받아와서 사용하는 방법:

1. `git remote update`
    - 내 로컬 깃에 원격 저장소의 최신 상태 갱신(pull 받는 것이 아님)

2. `git branch <리모트 레포지토리 이름>/<브랜치 이름>`
    - ex) `git branch origin/newFeature`

3. `git switch <브랜치 이름>`
    - ex) `git switch newFeature`

## 원격 저장소 및 로컬 저장소의 브랜치 확인하는 방법:

1. 로컬 저장소 브랜치 목록 확인
    - `git branch`

2. 원격 저장소 브랜치 목록 확인
    - `git branch -r`

3. 원격 & 로컬 저장소 브랜치 목록 확인
    - `git branch -a`

