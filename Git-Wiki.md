# Welcome to the Git wiki!

참고: [브랜치](https://cjh5414.github.io/get-git-remote-branch/)

## main 브랜치에 현재 브랜치를 병합하는 방법

- **주의**: 브랜치 간 병합 전에는 항상 두 브랜치가 **원격 레포지토리의 최신 상태 혹은 그 이후를 나타내고 있는지 확인**해야 불필요한 conflict를 막을 수 있다.

1. gitHub에서 pull request
    - 시나리오 1. conflict 발생 시: 리뷰 확인 및 로컬에서 main 브랜치를 현재 브랜치에 merge해서 conflict 사항들을 모두 해결 한 뒤 원격 레포지토리에서 merge
    - 시나리오 2. 로컬에서 미리 main 브랜치의 최신본을 현재 브랜치로 merge해서 conflict 사항들을 모두 해결한 뒤 gitHub에서 pull request

2. 로컬에서 merge
    - 로컬에서 main branch에 해당 브랜치를 merge한 뒤 main 브랜치 push
    - 정말 논의가 필요치 않다고 판단될 경우에만 이 방법으로 진행하도록 하자.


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
    




