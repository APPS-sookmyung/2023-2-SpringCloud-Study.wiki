# Section 4. Users Microservice
Written By [Lucy Oh](https://github.com/5jisoo)

## 🌱 Users Microservice 개요
### Users Microservice 구성
  - 신규 회원 등록
  - 회원 로그인 
  - 상세 정보 확인
  - 회원 정보 수정/삭제
  - 상품 주문
  - 주문 내역 확인
<img width="400" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/d3eb141d-7064-4151-92f0-73803a6bd6c5"/>

###  전체 API
<img width="850" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/a8d9ecae-98c4-4c7e-90bf-a15ce54557f2"/>

## 🌱 Users Microservice - welcome() 메소드

- application.yml
```yml
server:
  port: 0 # random port
spring:
  application:
    name: user-service
eureka:
  instance:
    instance-id: ${spring.application.name}:${spring.application.instance_id:${random.value}}
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka
```

<br>

- UserController
```java
    @GetMapping("/health_check")
    public String status() {
        return "It's Working in User Service";
    }
```

<br>

- `user-service/health_check` 를 실행하면 다음과 같은 화면 확인 가능: 정상 실행 확인!

<img width="600" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/b0cc7ca3-e4d6-458e-b6d2-909372e905e1">




## 🌱 Users Microservice - H2 DB 연동

## 🌱 Users Microservice - 사용자 추가

## 🌱 Users Microservice - JPA

## 🌱 Users Microservice - Spring Security 연동

## 🌱 이번주 과제 풀이