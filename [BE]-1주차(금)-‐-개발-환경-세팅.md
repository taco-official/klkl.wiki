# 개요
기본적인 프로젝트 개발 환경 세팅
- 깃 커밋 메시지 템플릿 적용
- PR 템플릿 적용
- Spring 프로젝트 생성
- github action 적용

## 깃 커밋 메시지 템플릿 적용
[Git commit message template 적용](https://github.com/taco-official/klkl-server/wiki/1%EC%A3%BC%EC%B0%A8(%EB%AA%A9)-%E2%80%90-Git-commit-message-template-%EC%A0%81%EC%9A%A9-%F0%9F%93%9D)

## GitHub Actions 적용
`github Actions`을 사용하여 통합시 테스트를 실행합니다.

### 필요한 이유
- 지속적인 통합 환경에서 빌드와 테스트를 통과한 코드만 통합하기 위해
- 빌드와 테스트의 자동화
### 적용 과정
1. 프로젝트의 최상위 폴더에 `workflows`폴더 생성
2. `Actions`에 사용할 `.yaml` 파일 작성
```yaml
name: Makefile CI

on:
  push:
    branches: [ "main", "develop" ]
  pull_request:
    branches: [ "main", "develop" ]
  workflow_dispatch:

jobs:
  setup:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.8

  build:
    needs: setup
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.8

      - name: Run build
        run: make build

      - name: Run test code
        run: make test

      - name: Run docker
        run: make up
```
### 동작 과정
```yaml
      - name: Checkout Repository
        uses: actions/checkout@v4
```
`actions/checkout@v4` 명령어를 통해 해당 워크플로우를 트리거한 커밋을 체크아웃합니다.
```yaml
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
```
`자바 17버전`을 설정합니다.
`Eclipse Temurin` 배포판을 사용합니다. 추후 `oracle`로 업데이트가 필요해 보입니다.
```yaml
      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.8
```
`gradle`을 `8.8버전`으로 설정합니다.
```yaml
      - name: Run build
        run: make build

      - name: Run test code
        run: make test

      - name: Run docker
        run: make up
```
빌드, 테스트 코드, docker 를 순서대로 실행하여 테스트합니다.

#### TRY
- 자바 배포판 점검
- gradle버전 점검
- 중복 발생하는 테스트 동작 점검 및 수정