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
