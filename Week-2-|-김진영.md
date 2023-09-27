# Week 2. Service Discovery 

## 1. Spring Cloud Netflix Eureka
* 여러 개의 인스턴스 : load balance 상황에서 가용할 수 있는 PC가 하나라면: 인스턴스 각각의 port번호를 부여해주어야함
* 여러 개의 가용할 수 있는 PC가 있다면: 포트번호는 그대로, 서버 IP를 다르게 
    * EX. http://my-server1:8080 , http://my-server2:8080 ... 
* `Service Discovery`: Eureka가 해주는 역할, 외부의 다른 마이크로 서비스를 검색하기 위해 사용되는 개념(like 전화번호부) -> 등록, 검색에 관련된 작업을 해줌 
1. Spring Cloud Eureka 서버에 먼저 인스턴스들의 위치 등을 `등록`
2. 클라이언트는 자신이 필요한 요청 정보를 Load Balancer나 API Gateway에 요청 정보를 전달 
3. 요청 정보가 Service Discovery에 전달
4. Service Discovery는 어디로 가라는 것을 반환해줌 (필요한 **서비스의 위치 반환**) 

## 2,3. Eureka Service Discovery - 프로젝트 생성 
* application.properties 대신 application.yaml을 사용하면 코드의 양을 줄일 수 있는게 장점..
* `@EnableEurekaServer`: 어노테이션을 지정해줌으로써 다음 코드들이 자동으로 eureka 서버로서 작동하게 될 것 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/67f53424-ea8e-43fc-ac86-71be981688c0)

* 가동한 서버로 이동했을 때 보이는 화면 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/d2ea7afa-967f-437c-a7be-70a3c489d065)

## User Service- 프로젝트 생성 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/223b5632-ac57-4327-a550-8c4b5adefdd8)

## User Service - 등록 
* `Description: Web server failed to start. Port 9001 was already in use.`: 2개의 configuration을 기존의 것을 복사하여 실행하면 위와 같은 에러 메시지가 뜬다. 포트 충돌의 문제 -> 포트 번호 변경 필요 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/18d59c2c-fdcf-4859-b7b2-3e588aec5170)
* 터미널에서 명령어를 통해 userservice 추가가 가능 (인텔리제이도 가능) 

## User Service- Load Balancer
* .yml에서 server.port를 0으로 하는 것은 랜덤포트를 사용하겠다는 의미 
* 아래의 설정을 통해 eureka 콘솔에서 2개가 정상적으로 인식되도록 함 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/73807093-5833-4450-9602-774d0651089c)

![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/1f818102-49af-4be5-ae5b-e92e9432a5f3)
