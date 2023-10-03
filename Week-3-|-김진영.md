# 2. API Gateway Service 

## API Gateway 란? 
* 마이크로서비스가 각각 변경이 되거나 추가가 되는 상황 
    * 엔드포인트를 직접 호출하였을 경우 client에 있는 application도 수정/배포 되어야함 
    * `API Gateway`: 마이크로서비스로 요청되는 모든 정보에 대해 일괄적으로 처리 가능 
        * 인증 및 권한 부여
        * 서비스 검색 통합
        * 응답 캐싱
        * 정책, 회로 차단기 및 QoS 다시 시도 
        * 속도 제한
        * 부하 분산
        * 로깅(로그를 기록), 추적, 상관 관계
        * 헤더, 쿼리 문자열 및 청구 변환
        * IP 허용 목록에 추가 
* `Netflix Ribbon` 
    * Spring Cloud에서의 MSA간 통신 
        1. RestTemplate: 인스턴스 만들고 접속하고자 하는 서버와 파라미터 전달하여 호출하는 방식
        2. Feign Client: 특정한 인터페이스를 만들어 추가적인 마이크로서비스를 등록하여 직접적인 서버의 주소, 포트번호 말고 마이크로서비스의 이름을 통해 자유롭게 호출할 수 있음. 
     * `Ribbon`: **Client side Load Balancer (Client side에서 사용할 수 있는 Load balancer)** 
         * 서비스 이름으로 호출 가능함 
         * Health Check 가능: Client 측 내부에 Ribbon이라는 서비스를 구축 
         * 외부에 있는 마이크로서비스를 호출하기 위해 ip:port 번호를 명시하는 것이 아니라 마이크로서비스의 이름(MSA)만 가지고 호출할 수 있음 
         * 현재(강의기준) Spring Cloud Ribbon은 Spring boot 2.4에서 Maintenance(보류, 새로운 기능을 추가하지 않고 있는 )상태임
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/b0f9ebe6-a105-4900-8ce0-45ceafb5c5de)
* Netflix Zuul 구현 
    * 구성: First Service, Second Service, Netflix Zuul(Gateway 역할)
    * Spring Cloud Zuul은 Spring Boot 2.4에서 Maintenance 상태 

## Netlix Zuul
* 일반적인 Controller와 @RestController의 차이: Request body와 Response의 바디를 구현하느냐, 제공되는 것을 사용하느냐의 차이
* 비동기 방식 처리가 불가능함 (단점)  

## Spring Cloud Gateway란? 
* zuul 서비스에서 등록했던 방식과 유사함
* 비동기처리가 가능해짐 (zuul과 달리) 
* `Netty started on port(s): 8000` : 비동기 내장 서버 가동 중이라는 의미 (원래는 Tomcat이었는데 SpringCloud gateway를 사용할 경우 비동기적으로 작동함) 
* Spring Cloud Gateway- Filter

    ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/4d9d96bf-fb4f-405b-9d5c-db0bd00e1cc7)
* Gateway Handler Mapping: gateway가 클라이언트로 부터 어떤 요청을 받았는지 요청 정보를 받음
* Predicate: 요청 정보에 대한 사전 조건을 분기해줌 
* Pre Filter/Post Filter: 요청정보 구성 가능 (작업 방법: Property/ Java Code) 


***
## 과제 
```
http://localhost:8000/first-service/3rd-homework 에 접속했을 때, filter를 통해 전달한 header 내용을 확인할 수 있도록 설정해주세요!
단 header 내용을 @RequestHeader 로 가져오지 않습니다!!
```
* 지수님이 주신 힌트로 코드를 작성하는데 감을 잡을 수 있었던 것 같다. 
* 요청 정보 전체를 가져오도록 HttpServletRequest 클래스를 사용하여 request 정보를 가져왔다. 
* 그리고 header라는 String 변수를 만들어서 request.getHeader("first-request") 를 통해 해당 헤더 정보를 가져오도록 하였다. 

![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/7d6f9331-1485-4e53-b584-d6fbbd956c5d)

* 아래는 성공한 모습! 

![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/917874a0-6141-422f-997f-47f28bda60d9)


***
## 해결했던 에러들 정리 
* (https://pigeon-blog.tistory.com/209) 에 정리함 
```
Exception in thread "main" java.lang.UnsupportedClassVersionError: org/springframework/boot/SpringApplication has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 58.0
    at java.base/java.lang.ClassLoader.defineClass1(Native Method)
    at java.base/java.lang.ClassLoader.defineClass(ClassLoader.java:1017)
    at java.base/java.security.SecureClassLoader.defineClass(SecureClassLoader.java:151)
    at java.base/jdk.internal.loader.BuiltinClassLoader.defineClass(BuiltinClassLoader.java:821)
    at java.base/jdk.internal.loader.BuiltinClassLoader.findClassOnClassPathOrNull(BuiltinClassLoader.java:719)
    at java.base/jdk.internal.loader.BuiltinClassLoader.loadClassOrNull(BuiltinClassLoader.java:642)
    at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:600)
    at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:178)
    at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:522)
    at com.example.apigatewayservice.ApigatewayServiceApplication.main(ApigatewayServiceApplication.java:10)

Process finished with exit code 1
`` 
