#  개발 환경 설정

- 로컬에서 원하는 경로에 이동(`cd`) 후 프로젝트를 clone 해온다.

```
git clone https://github.com/doozi316/Spring-MVC-React-JS.git
```

<br/>

## Tomcat 환경 설정

- Intellij 를 열고 clone 해온 프로젝트를 open 한다.
- 우측 상단의 Run 아이콘 왼쪽의 Edit Configurations... 를 클릭한다.
- 플러스 버튼 - Tomcat Server - local 클릭
- 아래 사항 채워 넣기
    - `Server` 탭
        - `Name` : tomcat
        - 오른쪽 상단의 `Configure...` : 톰캣 설치 경로 지정
        - 하단에 `Warning` 뜨면 `Fix` 버튼 누르기

<br/>

## Maven 환경 설정

### Install task

- 우측 상단의 Run 아이콘 왼쪽의 Edit Configurations... 를 클릭한다.
- 플러스 버튼 - Maven 클릭
- 아래 사항 채워 넣기
    - `Parameters` 탭
        - `Name` : install
        - 우측 상단의 폴더 아이콘 : 프로젝트 폴더 지정
        - `Command Line` : clean install

<br/>

### Build task

- 우측 상단의 Run 아이콘 왼쪽의 Edit Configurations... 를 클릭한다.
- 플러스 버튼 - Maven 클릭
- 아래 사항 채워 넣기
    - `Parameters` 탭
        - `Name` : build
        - 우측 상단의 폴더 아이콘 : 프로젝트 폴더 지정
        - `Command Line` : clean package

<br/>

> `clone` 후 초기 실행 시 생성해준 Config 들을 차례로 `install` - `build` - `tomcat` 실행시켜주면 된다.