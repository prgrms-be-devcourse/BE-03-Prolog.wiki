## 프로젝트 소개

![KakaoTalk_Photo_2023-02-12-17-39-02 001](https://user-images.githubusercontent.com/99165624/218303234-f622c76b-179c-44bb-b905-c7ded33f21ee.jpeg)

특정 서비스를 분석하여, 백엔드 API 서버를 클론해서 구현하는 프로젝트입니다. 데브코스만의 블로그를 구축함으로써 소속감을 높이고, 서로의 지식을 공유할 수 있는 장소를 만들고 싶어서 Velog를 분석하여 웹 블로그 서비스의 API 서버를 구현하였습니다. 

게시글에 대한 CRUD 기능을 제공하며, 이 외에도 최신 피드, 시리즈(카테고리), 태그, 좋아요, 프로필 이미지 변경, 등의 기능을 제공합니다.

## 프로젝트 목표

프로그래머스 데브코스만의 기술 블로그를 만들어서 지식을 공유해보자


## 🍌 팀원 소개

|                                                Scrum Master                                                |                                               Product Owner                                               |                                                 Developer                                                  |                                                 Developer                                                  |                                                   Mentor                                                   |                                                 Sub Mentor                                                 |
|:----------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------:|
| <img alt="img_3.png" height="100" src="https://avatars.githubusercontent.com/u/82203978?v=4" width="100"/> | <img alt="img.png" height="100" src="https://avatars.githubusercontent.com/u/53924962?v=4" width="100" /> | <img alt="img_1.png" height="100" src="https://avatars.githubusercontent.com/u/99165624?v=4" width="100"/> | <img alt="img_2.png" height="100" src="https://avatars.githubusercontent.com/u/59335077?v=4" width="100"/> | <img alt="img_4.png" height="100" src="https://avatars.githubusercontent.com/u/17922700?v=4" width="100"/> | <img alt="img_5.png" height="100" src="https://avatars.githubusercontent.com/u/41960243?v=4" width="100"/> |
|                                                    박현서                                                     |                                                    복신영                                                    |                                                    권주성                                                     |                                                    최은비                                                     |                                                     알                                                      |                                                    김용철                                                     |
|               SPRING 설정 파일 + 전역 예외 + 로그 관리 <br> POST의 TAG 기능 구현 <br> Restdocs to Swagger UI                |                         CI/CD <br> 무중단 배포 <br> AWS 서버 구축 <br> POST의 파일 업로드 기능 구현                          |                              SPRING SECURITY <br> User 관리 구현 <br> POST의 시리즈 기능 구현                              |                                                 주요 도메인 구현                                                  |                                                     -                                                      |                                                     -                                                      |



## 🍎 설계 및 문서
### 시스템 구조
![image](https://user-images.githubusercontent.com/53924962/217161845-76e7a883-1a46-4615-b626-08ff45453c8f.png)

### 프로젝트 구조

![Prolog Entity Diagram](https://user-images.githubusercontent.com/82203978/216908084-fe33471e-8504-4a66-a1fc-677f4e0da63b.png)

![Prolog Diagram](https://user-images.githubusercontent.com/82203978/216908199-611741cd-7f8a-4a76-b475-a686cf481ec8.png)

### ERD

![Prolog ERD](https://user-images.githubusercontent.com/59335077/216544649-2558127e-60e8-42de-89b6-ac2616651abb.png)

### Prolog API

- [GitHub Wiki](https://github.com/prgrms-be-devcourse/BE-03-Prolog/wiki/Restdocs)

<img width="1488" alt="image" src="https://user-images.githubusercontent.com/59335077/216903253-883019b6-5431-4d5e-b277-2923d6b6129b.png">

### CI/CD
<img width="1488" alt="image" src="https://user-images.githubusercontent.com/53924962/217017617-653b76e3-6c09-4ae9-ae7a-115e8bbb19ea.png">

## 🍒 배포

- ~~현재 접근 가능한 IP~~ (서버 지원 중단)

- [Docker Image](https://hub.docker.com/repository/docker/fortune00/prolog/general)

## 🍇 프로젝트 실행 방법

프로젝트 실행 전 아래 항목을 확인해주세요

- database(mysql)가 실행되고 있어야 합니다 (docker-compose 제외)
- kakao OAuth를 서비스를 사용하고 있어야 합니다
- 프로젝트에 필요한 환경 변수들을 지정해주어야 합니다

### 환경 변수

|        environment         |           description            |
|:--------------------------:|:--------------------------------:|
| SPRING_DATASOURCE_USERNAME |    db에 접속할 수 있는 사용자 username     |
| SPRING_DATASOURCE_PASSWORD |    db에 접속할 수 있는 사용자 password     |
|   SPRING_DATASOURCE_URL    |          접속하려는 db의 url           |
|         JWT_ISSUER         |             JWT 발행자              |
|       JWT_SECRET_KEY       |          JWT 검증을 위한 비밀키          |
|        REDIRECT_URI        | 카카오 로그인에서 사용할 OAuth Redirect URI |
|         CLIENT_ID          |      Kakao 앱 키(REST API 키)       |
|       CLIENT_SECRET        |     Kakao에서 보안을 위해 제공하는 비밀키      |
|       AWS_ACCESS_KEY       |     AWS에 접근하기 위한 ACCESS_KEY      |
|       AWS_SECRET_KEY       |     AWS에 접근하기 위한 SECRET_KEY      |

### using Github Project

1. github에서 프로젝트를 다운받는다

   ```git clone https://github.com/prgrms-be-devcourse/BE-03-Prolog```

2. .env.example 파일을 보고, .env 파일을 생성하거나 환경 변수를 지정해준다
3. build 후, jar 파일을 실행한다

    ```
    ./gradlew clean build
    java -jar build/libs/{prolog}.jar
    ```

### using Docker Image

1. docker를 설치한다
2. docker hub에서 docker image를 다운받는다, 자세한 경로는 [여기](https://hub.docker.com/repository/docker/fortune00/prolog/general)

   ```docker pull fortune00/prolog```

3. .env 파일을 만들고, 컨테이너를 실행한다

   ```docker run --env-file=.env -d fortune00/prolog```

### using Docker-Compose

1. docker-compose를 설치한다
2. docker-compose.yml 파일을 생성한다

   ```yml
   version : "3"
   services:
     db:
       container_name: prolog-db
       image: mysql
       environment:
         MYSQL_DATABASE: ${MYSQL_DATABASE}
         MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
       ports:
         - "3306:3306"
       volumes:
         - ./mysqldata:/var/lib/mysql
       restart: always
     app:
       container_name: prolog-app
       image: fortune00/prolog
       ports:
         - "8080:8080"
       working_dir: /app
       depends_on:
         - db
       restart: always
       environment:
         SPRING_DATASOURCE_USERNAME: ${SPRING_DATASOURCE_USERNAME}
         SPRING_DATASOURCE_PASSWORD: ${SPRING_DATASOURCE_PASSWORD}
         SPRING_DATASOURCE_URL: ${SPRING_DATASOURCE_URL} #IP 값으로 "prolog-db"를 넣어주세요
         JWT_ISSUER: ${JWT_ISSUER}
         JWT_SECRET_KEY: ${JWT_SECRET_KEY}
         CLIENT_ID: ${CLIENT_ID}
         CLIENT_SECRET: ${CLIENT_SECRET}
         REDIRECT_URI: ${REDIRECT_URI}
         AWS_ACCESS_KEY: ${AWS_ACCESS_KEY}
         AWS_SECRET_KEY: ${AWS_SECRET_KEY}
   ```

3. docker-compose.yml과 같은 경로에 .env 파일을 만들고, docker-compose를 실행한다

   ```docker-compose -d up```

## 테스트 커버리지
### Jacoco
<img width="870" alt="스크린샷 2023-02-06 오후 3 56 15" src="https://user-images.githubusercontent.com/99165624/216906078-bdd526e6-4d35-4d6e-9d75-10944409e0de.png">

### IntelliJ
<img width="423" alt="스크린샷 2023-02-05 오후 10 30 09" src="https://user-images.githubusercontent.com/99165624/216905990-7f85224a-df40-41e7-baaa-d284391e527d.png">


## 🫐 프로젝트 페이지

### 깃 브랜치 전략
![image](https://user-images.githubusercontent.com/53924962/218653176-55c5b01b-e637-4a8d-a217-1659be9ead95.png)

### [프로젝트 오버뷰](https://www.notion.so/backend-devcourse/overview-f09356adedf7471db50a76208fce7abc?pvs=4)

### [그라운드 룰](https://www.notion.so/backend-devcourse/7063f14625f147e291f45f371092d84a)

### [프로젝트 회고](https://www.notion.so/backend-devcourse/6a625fcd1af340b197cd24fba38f3c90)

### [프로젝트 노션 페이지](https://www.notion.so/backend-devcourse/Prolog-a038a633c3fc496ba0489beb2b15ef6c)

