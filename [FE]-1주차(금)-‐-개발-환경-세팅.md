# 패키지 매니저 설치 및 react 세팅

## nodejs 및 npm 설치

```bash
// n 설치
$ curl -L https://bit.ly/n-install | bash

// nodejs lts 버전 설치
$ n lts
```

```
💡 lts 버전이란?
- 일반적인 버전보다 오랜 기간 동안 지원을 받도록 설계된 버전
- 안정성과 보안에 중점을 둠
```

## react 앱 생성
- npx를 활용하여 임시 설치 
```bash
$ npx create-react-app klkl
```

<br>

# 개발에 필요한 패키지 설치

## 협업 툴

### ESlint
: 잠재적 오류, 버그, 스타일 오류 등을 식별하여 개발자에게 경고 또는 오류 표시   
→ 협업 과정에서 스타일 통일   
→ 코드의 품질을 높이고 일관성 향상   

- 설치
```bash
$ npm install -D eslint

// 기초 설정 파일 생성
$ npx eslint --init
```




