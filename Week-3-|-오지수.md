# Section 2. API Gateway Service
Written By [Lucy Oh](https://github.com/5jisoo)
## 🚪 API Gateway란?
### API Gateway의 구조
- API Gateway: 사용자가 설정한 라우팅 설정에 따라서 각각 엔드포인트로 클라이언트를 대신해서 요청하고 응답을 받으면 다시 클라이언트한테 전달해주는 프락시 역할을 함.
  - 시스템의 내부 구조는 숨기고 외부의 요청에 대해서 적절한 형태로 가공해서 응답 가능.

<img width="900" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/be89685d-6cfb-4265-9a81-cf20a9ad57cf"/>

위와 같이 API Gateway가 각각의 마이크로 서비스로 요청되는 모든 정보에 대해서 일괄적으로 처리 해줌. 
- 인증 및 권한 부여
- 서비스 검색 통합
- 응답 캐싱
- 정책, 회로 차단기 및 QoS 다시 시도
- 속도 제한
- 부하 분산
- 로깅, 추적, 상관 관계
- 헤더, 쿼리 문자열 및 청구 변환
- IP 허용 목록에 추가
 

### Netflix Ribbon
Spring Cloud 에서의 MSA간 통신을 구현하는 방법에는 2가지가 있음.
1. RestTemplate
```java
RestTemplate restTemplate = new RestTemplate();
restTemplate.getForObject("http://localhost:8080/", User.class, 200);
```

2. Feign Client
    - Feign Client: 특정한 인터페이스를 하나 생성하여 해당 인터페이스를 사용하여 웹으로 따로 호출하고 싶은 추가적인 마이크로 서비스의 이름을 등록하면? 그게 Feign Client임. 
    - Micre Service의 이름만 가지고 해당 서비스를 호출할 수 있음.
```java
@FeignClient("stores")
public interface StoreClient {
  @RequestMapping(method = RequestMethod.GET, value="/stores")
  List<Store> getStores();
```

- Ribbon : **Client side** Load Balancer (클라이언트 사이드에서 사용할 수 있는 로드밸런서)
  - **서비스 이름**으로 호출
  - Health Check: 해당하는 서비스가 정상적으로 작동 중인지 확인해줌. 

<br>

- Client Load Balancer: 클라이언트 프로그램 안에서 우리가 이동하고자 하는 마이크로 서비스의 주소값을 직접 관리하는 것.
<img width="650" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/4986e16c-17b7-4422-83dd-9d18b73d9054"/>

### Netflix Zuul
- API Gateway 역할과 동일한 역할을 수행함.
  - Routing
  - API Gateway
<img width="850" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/c882ae4e-c7a4-4297-abce-7349c0f1077a"/>

<br>

- 참고로 Spring Cloud Ribbon과 Spring Cloud Zuul은 Spring Boot 2.4 버전에서 Maintenance 상태임.
  - 더 이상 지원 서비스를 하지 않는 보류 상태.: [더 자세한 정보 - Spring 공식 블로그](https://spring.io/blog/2018/12/12/spring-cloud-greenwich-rc1-available-now#spring-cloud-netflix-projects-entering-maintenance-mode)
  - 스프링부트 버전이 낮다면 지원은 하지만, 최신 버전에서는 사용하지 않는 것을 추천함.
  - 아래 사진과 같이 대체 가능한 걸 사용하기!
<img width="758" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/4ea27b55-5afa-484d-a6a8-6d40441c04f0">


<br>

## 📹 Netflix Zuul - 프로젝트 생성
- Spring Boot 버전을 낮춰서 프로젝트를 생성하고 Zuul이 했던 역할, Gateway의 역할을 살펴보자.
- Lombok, Spring Web, Spring Eureka Client 를 포함하여 Spring Boot 2.3점대 버전으로 `first-service`, `second-service`를 생성해주자! 
  - `first-service`: port - 8081
  - `second-service`: port - 8082

<br>

- `first-service` 설정
```yml
server:
  port: 8081
spring:
  application:
    name: my-first-service # second-service: my-second-service라고 설정해줌.
eureka:
  client:
    fetch-registry: false
    register-with-eureka: false

```

<br>

- `zuul-service` project를 생성한다
- 설정 파일
  - first-service와 second-service 설정.
```yml
server:
  port: 8000
spring:
  application:
    name: my-zuul-service
zuul:
  routes:
    first-serice:
      path: /first-service/**
      url: http://localhost:8081
    second-service:
      path: /second-service/**
      url: http://localhost:8082
```

<br>

- 다음과 같이 `http://localhost:8000/first-service/welcome`에 접속했을 때, `http://localhost:8081/welcome`와 같은 결과를 볼 수 있다.
<img width="674" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/78ce54aa-7e83-491a-9477-1297a585c3a6">

- `http://localhost:8000/second-service/welcome`에 접속하면 `http://localhost:8082/welcome`와 같은 결과를 볼 수 있다.
<img width="694" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/fc0af23d-9e57-428d-a764-7db971ce0537">

통일되어있는 주소에서 사용자 요청에 따라 microservice를 다르게 요청한 예시!

## 🌿 Netflix Zuul - Filter 적용
- ZuulLoggingFilter class 생성
```
@Component
@Slf4j
public class ZuulLoggingFilter extends ZuulFilter {

    @Override
    public Object run() throws ZuulException {
        log.info("*************** printing logs: ");

        RequestContext currentContext = RequestContext.getCurrentContext(); // request 가져오기
        HttpServletRequest request = currentContext.getRequest();

        log.info("*************** " + request.getRequestURI());
        return null;
    }

    @Override
    public String filterType() {
        return "pre";
    }

    @Override
    public int filterOrder() {
        return 1;
    }

    /**
     * 필터 사용 여부
     *
     * @return
     */
    @Override
    public boolean shouldFilter() {
        return true;
    }
}

```

<br>

- filter 적용 확인하기: `http://localhost:8000/first-service/welcome` 를 호출하면 다음과 같은 로그를 확인할 수 있음.
<img width="900" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/260521d1-d45e-43d3-b65c-197a1e148f3e">


## ☁️ Spring Cloud Gateway란?, 프로젝트 생성하기
- zuul 서비스가 Maintenance 상태로 변경되면서 `Spring Cloud Gateway`가 그 자리를 대신하게 됨.
  - 비동기화 서비스 제공

- 설정 파일
```yml
server:
  port: 8000
eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
    service-url:
      defaultZone: http://localhost:8761/eureka
spring:
  application:
    name: apigateway-service
  cloud:
    gateway:
      routes:
        - id: first-service
          uri: http://localhost:8081
          predicates: # 조건
            - Path=/first-service/**
        - id: second-service
          uri: http://localhost:8082
          predicates: # 조건
            - Path=/second-service/**
```

<br> 

다음과 같이 중간에 Netty라는 비동기 내장 서버가 작동됨을 확인할 수 있음.

<img width="900" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/26230ee7-b576-438b-93fd-8a13b3bfff5e"><br><br>


하지만 `http://localhost:8000/first-service/welcome` 라고 요청하면? `404 Not Found Error` 발생!
- 실제로는 `http://localhost:8081/fist-service/welcome`이라고 요청이 되는 것!

<br>

`FirstServiceController`와 `SecondServiceController`의 RequestMapping을 각각 `@RequestMapping("/first-service")`, `@RequestMapping("/second-service")`로 바꾸어 테스트를 진행
- 다음 사진과 같이 정상 호출 테스트 완료: Microservice mapping 정보 등록 테스트 완료
<img width="620" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/4d48f28e-1554-4853-abfe-e8b736457091">


## 🪴 Spring Cloud Gateway - Filter 적용
### Filter 적용 과정
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/6b5511cf-fe48-4201-8c32-d54fbb9e3652)
1. Client → Spring Cloud Gateway에 요청을 전달
2. Gateway에서 `First Service` 또는 `Second Service`로 갈지 판단한 다음에 서비스의 요청을 분기해준다.
    - Gateway에서 Client에 어떤 요청이 들어왔는지 요청 정보를 먼저 받음.
    - 요청에 대한 사전 조건 - 어떤 이름으로 요청되었는지 - 을 통해 분기해준다. : `predicate` 영역에서 조건을 분기함.
    - 사전, 사후 필터를 각각 `Pre Filter`, `Post Filter`로 작성함.

### Filter using Java Code - Filter Config
- 자바 코드로 라우팅 정보 설정하기
  - 이전에 `application.yml`에서 설정한 라우팅 정보는 주석 처리 한 뒤, 진행하기!
```java
@Configuration
public class FilterConfig {
    @Bean
    public RouteLocator gatewayRoutes(RouteLocatorBuilder builder) {
        return builder.routes()
                .route(
                        r -> r.path("/first-service/**") // 1. 경로 확인
                                .filters(filter -> filter // 2. filter 적용
                                        .addRequestHeader("first-request", "first-request-header")
                                        .addResponseHeader("first-response", "first-response-header"))
                                .uri("http://localhost:8081")) // 3. url 이동
                .route(
                        r -> r.path("/second-service/**")
                                .filters(filter -> filter
                                        .addRequestHeader("second-request", "second-request-header")
                                        .addResponseHeader("second-response", "second-response-header"))
                                .uri("http://localhost:8082"))
                .build();
    }
}
```

<br>

- first-service, second-service에서 request정보를 출력하는 코드를 추가하고, 테스트하면 다음과 같은 결과를 얻을 수 있음.
```java
    // request header 정보 출력 코드 추가

    @GetMapping("/message")
    public String message(@RequestHeader("first-request") String header) {
        log.info(header);
        return "Hello World in First Service.";
    }
```

<br>

- 다음과 같이 로그를 통해 request-header 값을 확인할 수 있고, postman에서 response의 header값 또한 확인할 수 있다.
<img width="900" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/26dbe931-779a-4799-b2c1-c92b5e131d9d">
<img width="900" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/7fffdc57-54e0-41b7-aaa2-5b7b1bca2cca">

### Filter using Property - application.yml

application.yml 파일을 사용해서 다음과 같이 filter를 지정해줄 수도 있음.

```yml
spring:
  application:
    name: apigateway-service
  cloud:
    gateway:
      routes:
        - id: first-service
          uri: http://localhost:8081
          predicates: # 조건
            - Path=/first-service/**
          filters: # 띄어쓰기에 유의한다
            - AddRequestHeader=first-request, first-request-header2
            - AddResponseHeader=first-response, first-response-header2
        - id: second-service
          uri: http://localhost:8082
          predicates: # 조건
            - Path=/second-service/**
          filters:
            - AddRequestHeader=second-request, second-request-header2
            - AddResponseHeader=second-response, second-response-header2
```

- 필터 적용 성공!

<img width="850" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/fc3d793c-7c45-48d4-bb21-39074629019d">
<img width="971" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/79367a9e-11d6-4f78-bf93-e88a044b4a33">


