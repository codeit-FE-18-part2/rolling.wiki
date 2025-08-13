## 사용 기술

- UI : React, styled-components
- Routing : react-router
- 상태 관리 : React Context API
- API 통신 : axios

## 이름 규칙

- 파일 이름은 kebab case를 따른다. (e.g. `items-page.jsx`)
- Component 이름은 pascal case를 따른다. (e.g. `ItemsPage`)
- 변수 및 함수 이름은 camel case를 따른다. (e.g. `items`, `itemsList`, `getItems()`)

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
