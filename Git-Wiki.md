# Welcome to the Git wiki!

## 리모트 레포지토리에만 존재하는 브랜치를 로컬에 받아와서 사용하는 방법:

1. `git remote update`
    - 원격 저장소의 최신 내용으로 갱신

2. `git branch <리모트 레포지토리 이름>/<브랜치 이름>`
    - ex) `git branch origin/newFeature`

3. `git switch <브랜치 이름>`
    - ex) `git switch newFeature`