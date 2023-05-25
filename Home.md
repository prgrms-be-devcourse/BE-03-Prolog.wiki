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

