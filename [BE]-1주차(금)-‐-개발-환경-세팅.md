# Spring 환경 세팅

## java 17버전

제일 최신의 LTS로 java8이나 java11에서 추가된  기능이 있기 때문.

```
💡 LTS 란?

Long Term Support라는 의미로 장기적으로 버전을 지원한다는 의미.
안정적인 프로그램을 구현할 때 LTS버전을 많이 고려한다.
```


### 긴 시간 서비스 제공

java8와 거의 같은 기간동안 서비스를 제공하기 때문에 선택했다.

![Untitled](https://github.com/user-attachments/assets/df254d3c-b911-4683-a1c8-9a81c95dd21a)

### 추가 기능

1. String을 여러 줄 작성할 때 텍스트 블록 `“””` 을 사용하여 가독성을 향상 시킬 수 있다.
2. `record` class의 제공을 통해 불변객체 생성시 `Getter`, `Setter`, `toString`, `equals`, `hashCode` 등과 같은 매소드의 구현을 자동화 해준다.
3. 해당 `record` class를 이용해 `DTO` 등과 같은 Data Object 용도로 간편하게 사용하기 위해 17버전을 선택.

```
💡 `record` class의 특징

1. `final` class이기 때문에 상속이 불가하다.
2. `private final` field 이외의 인스턴스 필드를 생성할 수 없다.
```

### Spring 버전 관련 이유

1. GraalVM을 도입하여 어플리케이션의 시작 시간을 단축하고 메모리 사용량을 최소화하여 성능 최적화가 됨.
2. Spring Boot 3.0이상 버전에선 java17 이상 버전을 제공한다.
3. Java17을 사용하여 최신 기술 스택을 사용해 볼 수 있다. 

# Commit 템플릿 세팅

## 개요

commit 컨벤션을 편리하게 적용할 수 있도록 커밋 템플릿을 적용

## 템플릿이 필요한 이유

커밋 메시지를 작성할 때 일관성과 품질을 유지하기 위해 미리 정의된 형식을 제공한다.

## 템플릿 작성

깃 컨벤션을 기준으로 `.gitmessage.txt`를 작성

```
# 커밋 메시지 템플릿
# - 형식: <jira issue key>/<type>: <short summary>
# ▼ <header> 작성

# ▼ <빈 줄>

# ▼ <body> 작성

# ▼ <빈 줄>

# ▼ <footer> 작성

# 작성 형식 설명
#   - 일반 커밋
#     <header>
#		 <jira issue key>
#           - jira issue key 알아서 넣으세용
#        <type>
#		    - feat: 새로운 기능 추가
#           - fix: 버그 수정
#           - docs: 문서 수정
#           - style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
#           - design: 사용자 UI 변경 (CSS 변경 등)
#	        - refactor: 코드 리팩토링
#           - test: 테스트 코드, 리팩토링 테스트 코드 추가
#           - chore:	빌드 업무 수정, 패키지 매니저 수정, production code와 무관한 부분들 (.gitignore, build.gradle 같은)
#           - comment:	주석 추가 및 변경
#           - rename: 파일, 폴더명 수정
#           - remove: 파일, 폴더 삭제
#       <short summary>
#           - 필수 입력
#           - 변경 사항을 간결하게 설명
#           - 첫글자 소문자, 현재 시제, 명령문으로 마지막에 .(마침표) 없이 작성
#
#     <body>
#       - 최소 20자 필수 입력(<type>docs 제외)
#       - 현재 시제, 명령문으로 작성
#       - 변경 사항의 동기(왜)를 설명
#       - 변경 효과를 설명하기 위해 이전 동작과 현재 동작의 비교를 포함할 수 있음
#
#     <footer>
#       - Breaking Changes, deprecations 또는 이 커밋이 close하거나 연관된 깃헙 이슈, 지라 티켓, 풀리퀘스트 포함
#       - 예시
#         - 1. Breaking Changes
#           BREAKING CHANGE: <breaking change 요약>
#           <빈 줄>
#           <breaking change 설명 + migration 지시>
#           <빈 줄>
#           <빈 줄>
#           Fixes #<issue number>
#         - 2. deprecations
#           DEPRECATED: <deprecated 된 것>
#           <빈 줄>
#           <deprecation 설명 + 추천 update 경로>
#           <빈 줄>
#           <빈 줄>
#           Closes #<pr 번호>
#
#   - Revert 커밋
#     <header>
#       revert: <revert 대상 커밋의 헤더>
#     <body>
#       - This reverts commit <revert 대상 커밋의 SHA>
#       - revert 이유에 대한 명확한 설명

```

## 템플릿 적용

1. 프로젝트의 루트폴더에 `.gitmessage.txt`를 저장
2. `git config --local commit.template .gitmessage.txt` 명령어로 적용
3. 터미널에 `git commit`명령어 입력시 템플릿이 나오게 됩니다.
4. `intellij IDEA`에도 자동으로 적용되어 사용할 수 있습니다.

## 템플릿 작동 원리

커밋 메시지 템플릿은 Git의 `commit.template` 설정을 통해 지정된 파일의 내용을 커밋 메시지 작성 시 기본으로 불러온다.
(`#`) 으로 시작하는 라인은 주석으로 간주된다.
이러한 주석은 실제 커밋 메시지에 포함되지 않는다.
이느 Git의 `commit.cleanup` 설정이 기본적으로 `strip` 으로 설정되어 있어 주석을 자동으로 제거해준다.

### `commit.cleanup`

커밋 메시지를 커밋하기 전에 어떻게 정리할지를 결정하는 옵션

### 모드

1. `strip`:
    - 선행 및 후행 빈 줄, 후행 공백, 그리고 주석을 제거하고 연속된 빈 줄을 하나로 합친다.
2. `whitespace`:
    - `strip` 과 동일하지만 주석은 제거하지 않는다.
3. `verbatim`:
    - 메시지를 전혀 변경하지 않는다.
4. `default`:
    - 메시지를 편집할 때는 `strip` 과 동일하게 동작하고,
    그렇지 않을 때는 `whitespace` 와 동일하게 동작한다.

## 설정 명령어

`git config --[ local | global ] commit.cleanup strip`

# PR 템플릿 세팅

## 필요한 이유

주로 깃으로 협업을 하게 되면, 팀원들이 각자 맡은 기능들을 서로 다른 브랜치에서 구현하고 이후 `develop` 브랜치에 병합하는 방식으로 진행하게 된다. 이때 팀원이 작성한 코드에 문제점은 없는지, 개선할 점은 없는지에 대해 다른 팀원들이 꼼꼼히 확인해주고 병합을 approve해야 한다. 이 경우에 PR 템플릿을 둔다면 코드 작성자가 PR 요청을 올리면서 작업 내용을 점검할 수 있고, 코드리뷰를 해주는 팀원의 입장에서도 정리된 PR 내용을 보면서 코드를 쉽게 파악할 수 있다.

## 세팅하는 방법

1. 레파지토리 안에 `.github`라는 이름의 디렉토리를 생성한다.
2. `.github` 디렉토리 하위에 `pull_request_template.md` 파일을 생성하고, 템플릿에 넣고 싶은 내용들을 markdown 형식으로 작성해준다.
3. 해당 변경 사항을 `main` 브랜치에 적용해야 템플릿 사용이 가능하다.

## 들어가면 좋을 내용들

- **연관된 이슈** : 변경된 코드 내용을 보기 전에 어떤 이슈에 대한 코드인지 먼저 확인할 수 있다.
    - Github Issue를 사용한다면 여기에 Issue 숫자를 언급해주자.
    - JIRA를 사용하여 협업하는 경우에는 해당 이슈(태스크)의 링크를 달아준다.
- **작업 내용** : 해당 PR에서 작업한 내용을 간단하게 정리한다.
- **작업 브랜치명** : 어떤 브랜치에서 작업을 했는지 적는다.
- **스크린샷** : 줄글로만 변경된 사항을 설명하기 어려운 경우에 이미지를 첨부한다. 필수 사항은 아니다.
- **리뷰 요구사항** : 코드를 작성하면서 헷갈렸던 점이나, 개선이 필요하다고 생각하는 점 등을 작성할 수 있다.

```python
> 타입(지라 이슈키): 설명

## 📌 연관된 이슈
> 지라 이슈 링크

## 📝 작업 내용
> 이번 PR에서 작업한 내용을 간략히 설명해주세요(이미지 첨부 가능)

## 🌳 작업 브랜치명
> 현재 작업중인 브랜치를 적어주세요

## 📸 스크린샷 (선택)

## 💬 리뷰 요구사항 (선택)
> 리뷰어가 특별히 봐주었으면 하는 부분이 있다면 작성해주세요
```

# Docker 세팅

## 필요한 이유

- 개발 및 배포 프로세스를 단순화하고 효율적으로 컨트롤하기 위해 컨테이너화함

## 환경 세팅

### Dockerfile 작성

```docker
FROM openjdk:17-jdk

# JAR_FILE 변수 정의 -> 기본적으로 jar file이 2개이기 때문에 이름을 특정해야함
ARG JAR_FILE=./build/libs/klkl-0.0.1-SNAPSHOT.jar

# JAR 파일 메인 디렉토리에 복사
COPY ${JAR_FILE} app.jar

# 시스템 진입점 정의
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

- `openJDK 17`을 이용하여 컴파일된 `jar`파일을 해당 컨테이너 안에서 실행시킨다.

### compose.yaml 작성

```
💡 깨알 상식

확장자 `yml`과 `yaml`은 같은 확장자이다. 원래는 `yaml`(YAML Ain’t Markup Language)가 원래 확장자명이며 `yml`은 윈도우(window) 운영체제가 초기 버전에서는 확장자가 3자 제한이 있었을 때 생긴 확장자명이다.
```

```yaml
version: "3"
services:
  spring:
    build: .
    ports:
      - 8080:8080
```

- 당장은 컨테이너가 하나 밖에서 없어서 사용하지 않아도 되지만, 여러 컨테이너가 생길 것이기 때문에 미리 세팅
- 백엔드 환경인 `spring boot`는 `apach`사의 `tomcat`을 이용하기 때문에 개발 환경에선 기본 포트인 `8080`으로 포트를 열어준다.

## Makefile 작성

```makefile
DOCKER_ID := $(shell docker ps -aq)
DOCKER_IMAGE := $(shell docker images -q)
DOCKER_VOLUME := $(shell docker volume ls -q)

up:
	@make build
	docker compose up --build -d

down:
	docker compose down

compile:
	@./gradlew classes

build:
	@make clean
	@./gradlew build

test:
	@./gradlew test

log:
	docker compose logs

clean:
	@./gradlew clean

fclean:
	@make clean
	$(if $(DOCKER_ID), docker rm -f $(DOCKER_ID))
	$(if $(DOCKER_VOLUME), docker volume rm $(DOCKER_VOLUME))
	$(if $(DOCKER_IMAGE), docker rmi $(DOCKER_IMAGE))

re:
	@make fclean
	@make up

.PHONY: up down compile build test log clean fclean re
```

- 위의 도커 컨테이너를 올려주기 위해서는 사전에 java 코드를 컴파일하는 작업이 필요하여 모든 작업처리를 `Makefile`로 관리하기로 하였다.

# Github Actions 세팅

## 개요

`github Actions`을 사용하여 통합시 테스트를 실행합니다.

## 필요한 이유

- 지속적인 통합 환경에서 빌드와 테스트를 통과한 코드만 통합하기 위해
- 빌드와 테스트의 자동화

## 적용 과정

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

## 동작 과정

```yaml
      - name: Checkout Repository
        uses: actions/checkout@v4
```

- `actions/checkout@v4` 명령어를 통해 해당 워크플로우를 트리거한 커밋을 체크아웃합니다.

```yaml
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
```

- `자바 17버전`을 설정합니다.
- `Eclipse Temurin` 배포판을 사용합니다. 추후 `oracle`로 업데이트가 필요해 보입니다.

```yaml
      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.8
```

- `gradle`을 `8.8버전`으로 설정합니다.

```yaml
      - name: Run build
        run: make build

      - name: Run test code
        run: make test

      - name: Run docker
        run: make up
```

- 빌드, 테스트 코드, docker 를 순서대로 실행하여 테스트합니다.

## TRY

- 자바 배포판 점검
- gradle버전 점검
- 중복 발생하는 테스트 동작 점검 및 수정