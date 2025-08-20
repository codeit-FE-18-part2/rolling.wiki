## Commit message

- `type [#issue] message` 형식으로 작성
- type : 이 commit에 포함된 작업의 종류
    - `feat` : 기능이 변경되는 작업 (새 코드 작성, 기존 코드 변경, 삭제 등)
    - `refactor` : 기능이 변경되지 않는 작업 (코드 정리/개선, 오타 수정 등)
    - `fix` : 오류, 버그 수정 작업
    - `config` : 프로젝트 설정 작업
    - `docs` : 문서 작업 (e.g. `README.md`)
- issue : 이 commit과 관련된 GitHub issue number
- message : commit에 포함된 작업 내용
  - Message는 간결하면서도 쉽게 알 수 있도록 작성
  - 내용이 너무 길어지거나 message 만으로 설명하기 어려운 경우 footer(description)에 상세하게 작성

## Branch 전략

### Branch 종류

- `main` : 배포할 수 있는 production ready code가 있는 branch
- `develop` : 개발 단계의 code가 있는 branch
- `feature/#{issue}` : 기능 개발 및 수정 작업 중인 branch
  - `issue` : GitHub issue를 생성했을 때 매겨지는 번호 (e.g. `feature/#10`)

### 작업 진행 중 branch 사용 흐름

1. 개발할 작업을 GitHub issue에 생성
2. `upstream:develop` branch의 최신 commit에서 `feature/#{issue}` branch 생성
3. `feature/#{issue}` branch에서 개발 진행
4. 개발이 완료되면 `origin:feature/#{issue}`로 push

## 코드 리뷰

- PR 생성 시, merge 방향을 자기 자신의 repository(`origin`)에서 팀 repository(`upstream`)으로 향하도록 설정한다.
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/13b6b961-edeb-4203-9220-7603d0e0ed7f" />
- PR 제목은 `[#issue] 작업 내용` 형식으로 작성한다.
- PR 본문은 template 형식에 맞게 **bullet list**로 작성한다.
- PR 생성 후, 오른쪽 sidebar에서 아래와 같이 설정한다.
  - Reviewers : 모든 팀원들을 reviewer로 추가한다.
    - `auto-assign` bot에 의해 자동으로 추가되도록 설정되어 있으므로 직접 추가하지 않아도 됨
  - Assignee : 이 PR을 작업한 사람. 리뷰가 완료되었을 때 **PR은 assignee만 merge 할 수 있다.**
    - 일반적으로 PR을 생성한 사람(자기 자신)을 설정
  - Project : _**설정하지 않는다.**_
    - Project(칸반 보드)에는 issue만 추가한다.
    - 어차피 issue와 PR이 서로 연결되어 쉽게 찾아갈 수 있기 때문에, PR은 Project에 노출하지 않는다.
  - Development : 이 PR과 관련된 issu를 연결한다. 
    - PR을 만들 때 작성한 issue number에 해당하는 issue를 연결한다.
    - PR이 merge되면 연결된 issue의 상태가 자동으로 완료(Done)로 전환되므로 할 일 관리에 용이
- Comment는 아래와 같이 관리한다.
  1. 수정이 필요한 comment 1개에 대해 commit 1개로 수정한다.
  2. 수정 완료 및 commit을 push한 comment는 resolve 버튼을 눌러서 닫는다. (reviewer가 수정이 완료되었음을 알 수 있도록)
  3. 수정이 필요하지 않은 comment는 resolve 하지 않는다.

## 할 일 및 일정 관리

1. 개발을 시작하기 전에 GitHub issue를 먼저 생성한다.
  - GitHub repository의 [Issues] 탭에서 만드는 경우,
    1. issue를 만들고 `Project` 항목에 `Rolling` project를 추가한다.
    2. Project board로 이동해서 생성한 issue의 상태를 설정한다. 
      - 바로 개발을 시작하지 않는다면 'To Do'로 설정
      - 바로 개발을 시작한다면 'In Progress'로 설정
  - Project board에서 직접 만드는 경우,
    1. Project board에서 
2. 해당 issue 번호로 `feature/#ISSUE` 형식의 branch를 만들고 개발한다.
3. 해당 issue 번호로 `TYPE [#ISSUE] MESSAGE` 형식의 commit message를 작성한다.
4. PR을 만들면 `Development` 항목에 연관된 issue를 연결한다.