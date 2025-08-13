## 설정

### Prettier

- VSCode 확장 프로그램 'Prettier'를 설치하고, VSCode의 기본 formatter를 'Prettier'로 설정한다.
- VSCode의 'format on save' 기능을 활성화해서 파일을 저장할 때마다 formatting을 자동 실행하도록 설정한다.
- 프로젝트 기간과 팀원들의 숙련도를 고려하여 기본 설정 그대로 사용한다.

### ESLint

- VSCode 확장 프로그램 'ESLint'를 설치하여, React 프로젝트를 만들 때 설치된 ESLint를 사용하도록 설정한다.
- 개발 중 ESLint가 발생시키는 error를 포함하여 어떤 error도 발생하지 않는 상태로 commit 한다.
- 프로젝트 기간과 팀원들의 숙련도를 고려하여 추가 규칙 없이 기본 설정 그대로 사용한다.

## 이름 규칙

- 파일 이름은 kebab case를 따른다. (e.g. `items-page.jsx`)
- Component 이름은 pascal case를 따른다. (e.g. `ItemsPage`)
- 변수 및 함수 이름은 camel case를 따른다. (e.g. `items`, `itemsList`, `getItems()`)
- 이름을 축약하지 않는다. (e.g. ❌ `nextBtn` -> ✅ `nextButton`)

## Commit message 규칙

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
5. Upstream repository에서 PR 생성 
  - Merge 방향이 `{username}:feature/#{issue}` -> `codeit-FE-18-part2:develop` 인지 확인
  - 예시<br>
    <img width="700" alt="image" src="https://github.com/user-attachments/assets/13b6b961-edeb-4203-9220-7603d0e0ed7f" />
6. 코드 리뷰 후 merge

## 
