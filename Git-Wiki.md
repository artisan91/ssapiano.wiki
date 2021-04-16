# Welcome to the Git wiki!

참고: https://cjh5414.github.io/get-git-remote-branch/

## 원격 저장소 및 로컬 저장소의 브랜치 확인하는 방법:

1. 로컬 저장소 브랜치 목록 확인
    - `git branch`

2. 원격 저장소 브랜치 목록 확인
    - `git branch -r`

3. 원격 & 로컬 저장소 브랜치 목록 확인
    - `git branch -a`

## 리모트 레포지토리에만 존재하는 브랜치를 로컬에 받아와서 사용하는 방법:

1. 내 로컬 깃에 원격 저장소의 최신 상태 갱신(pull 받는 것이 아님) 
    - `git remote update`

2. 원하는 브랜치로 이동
    - `git switch <브랜치 이름>`
    - 현재 로컬 브랜치 리스트에 해당 브랜치 이름이 없다고 하더라도, 만약 원격 레포지토리에 존재하는 브랜치 이름이라면 자동으로 원격 레포지토리의 해당 브랜치를 추적하도록 설정된다.
    - ex) `git switch newFeature`
    




