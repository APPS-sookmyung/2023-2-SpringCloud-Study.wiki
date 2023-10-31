# Section 2. API Gateway Service
Written By [Lucy Oh](https://github.com/5jisoo)
## 🐇 Spring Cloud Gateway - Custom Filter 적용
### 등록하는 법

다음과 같은 CustomFilter 클래스를 생성시킵니다.
- 필수적으로 AbstractGatewayFilterFactory 클래스를 상속받아야 함.
- apply() 메소드를 상속받아 구현 > GatewayFilter 객체를 반환. : apply에서 작업하고 싶은 내용을 작성하면 됨.
  - Gateway 객체는 interface. OrderedGatewayFilter 자식 클래스를 사용해 생성하고 반환함.
  - OrderedGatewayFilter 클래스를 확인해보면 다음과 같이 GatewayFilter와 int를 생성자 매개변수고 가지고 있음을 확인할 수 있음.
<img width="680" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/9b86b467-9618-4070-a805-5fe610692346">

- lambda함수의 매개변수로 exchane와 chain 객체를 전달 받음.
  - exchange로부터 서버 객체의 req, res를 받아올 수 있음.
- Spring Webflux 2.0 버전을 사용함.
  - 기존의 Spring MVC 패턴에서 ServletRequest와 ServletResponse 를 주로 사용하지만, <br> Spring 5.0에서 새롭게 도입된 WebFlux 기능을 사용함.
  - Server req, res를 쉽게 사용할 수 있도록 도와주는 것이 ServerWebExchange.
  - GatewayFilterChain 객체는 다양한 필터들을 연결해서 작업을 해줌.
- Mono 데이터 타입은 웹플럭스(스프링5 에서 추가되어 있는 기능) 비동기 방식의 단일 값 처리에서 주로 사용됨.


``` java
@Component
@Slf4j
public class CustomFilter extends AbstractGatewayFilterFactory<CustomFilter.Config> {

    public CustomFilter() {
        super(Config.class);
    }

    @Override
    public GatewayFilter apply(Config config) {
        // Custom Pre Filter
        return ((exchange, chain) -> {
            // import 유의
            ServerHttpRequest request = exchange.getRequest();
            ServerHttpResponse response = exchange.getResponse();

            log.info("Custom PRE filter: request id -> {}", request.getId());

            // Custom Post Filter
            // 비동기 단일 값 전달: Mono
            return chain.filter(exchange).then(Mono.fromRunnable(() -> {
                log.info("Custom POST filter: response code -> {}", response.getStatusCode());
            }));
        });
    }

    public static class Config {
        // Put the configuration properties

    }
}
```

<br>

- 포스트맨 테스트
<img width="558" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/92d986e0-0c3e-4f56-a931-e9f219d9ac2a">

<br>

- 로깅 확인
<img width="793" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/153a176e-4460-4f03-ac60-1d15328fa854">

<br>

## 🐇 Spring Cloud Gateway - Global Filter
글로벌 필터는 **가장 먼저 실행**되고, **가장 나중에 종료**된다!

- GlobalFilter class
```java
@Component
@Slf4j
public class GlobalFilter extends AbstractGatewayFilterFactory<GlobalFilter.Config> {

    public GlobalFilter() {
        super(Config.class);
    }

    @Override
    public GatewayFilter apply(Config config) {
        return ((exchange, chain) -> {
            ServerHttpRequest request = exchange.getRequest();
            ServerHttpResponse response = exchange.getResponse();

            log.info("Global PRE baseMessage: {}", config.getBaseMessage());

            if (config.isPreLogger()) {
                log.info("Global Filter Start: request id -> {}", request.getId());
            }

            return chain.filter(exchange).then(Mono.fromRunnable(() -> {
                if (config.isPostLogger()) {
                    log.info("Global Filter End: request code -> {}", response.getStatusCode());
                }
            }));
        });
    }

    @Data
    public static class Config {
        private String baseMessage;
        private boolean preLogger;
        private boolean postLogger;
    }
}

```

<br>

- yaml 파일 설정. spring.cloud.gateway.default-filters 에서 설정을 해준다!
<img width="548" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/64d9b231-fc67-48fb-ac24-36b0c0f854ec">

<br>

- 로깅 테스트
  - Global Filter가 가장 먼저 실행 그리고 가장 나중에 종료되는 것을 확인할 수 있음.
  - yaml 파일을 통해 설정해준 base Message 확인 가능.

<img width="772" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/225dce46-ede5-4172-9622-783adecfdb88"><br>

<br>

## 🐇 Spring Cloud Gateway - Logging Filter

- LoggingFilter class
```java
@Component
@Slf4j
public class LoggingFilter extends AbstractGatewayFilterFactory<LoggingFilter.Config> {

    public LoggingFilter() {
        super(Config.class);
    }

    @Override
    public GatewayFilter apply(Config config) {
        GatewayFilter gatewayFilter = new OrderedGatewayFilter((exchange, chain) -> {
            ServerHttpRequest request = exchange.getRequest();
            ServerHttpResponse response = exchange.getResponse();

            log.info("Logging PRE baseMessage: {}", config.getBaseMessage());

            if (config.isPreLogger()) {
                log.info("Logging PRE Filter: request id -> {}", request.getId());
            }

            return chain.filter(exchange).then(Mono.fromRunnable(() -> {
                if (config.isPostLogger()) {
                    log.info("Logging POST Filter: request code -> {}", response.getStatusCode());
                }
            }));
        }, Ordered.HIGHEST_PRECEDENCE); // 두 번째 매개 변수는 필터의 우선순위를 지정함.

        return gatewayFilter;
    }

    @Data
    public static class Config {
        private String baseMessage;
        private boolean preLogger;
        private boolean postLogger;
    }
}
```

<br>

- yaml 파일 설정
``` yaml
spring:
  application:
    name: apigateway-service
  cloud:
    gateway:
      default-filters:
        - name: GlobalFilter
          args:
            baseMessage: Spring Cloud Gateway Global Filter
            preLogger: true
            postLogger: true
      routes:
        - id: first-service
          uri: http://localhost:8081
          predicates: 
            - Path=/first-service/**
          filters: 
            - CustomFilter
        - id: second-service
          uri: http://localhost:8082
          predicates: 
            - Path=/second-service/**
          filters:
            - name: CustomFilter
            - name: LoggingFilter # Logging Filter는 Second Service에만 적용함.
              args:
                baseMessage: Hi, there.
                preLogger: true
                postLogger: true
```

<br>

- 실행 확인하기
  - 이상하게도 Global Filter 보다 Logging Filter가 먼저 실행하고, 나중에 종료함.
  - 이전에 OrderedGatewayFilter 객체를 생성할 때 두 번째 인자 값으로 `Ordered.HIGHEST_PRECEDENCE`라고 설정했기 때문에, 우선순위가 가장 높아짐.
    - 만약 해당 값을 `Ordered.LOWEST_PRECEDENCE`로 설정한다면, 다시 우선순위가 내려가서 Global Filter가 먼저 실행하고, 나중에 종료하게 됨.
<img width="787" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/b9db46a1-c8dc-4a27-93c5-8e414eae74e0">

<br>


## 🐇 Spring Cloud Gateway - Load Balancer

<img width="800" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/8c4958cc-da77-44ad-b6e2-00c6a03bd02d">

1. 클라이언트가 요청을 하면?
2. Eureka Server에 해당 요청이 어느 micro service에 있는지 확인하고 해당 요청이 확인한 micro service로 포워딩 됨.
3. 이후 First Service 혹은 Second Service로 요청이 전달되고 값이 반환되는 것.

<br>

### yml 파일 설정하기

- `api-gateway-service`의 yml 파일 수정
  - `first, second service`의 yml 파일도 동일하게 수정해줌.
``` yml
eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka
```

<br>

- `api-gateway-service`의 yml 파일에 load balancer 설정 추가.
- `uri: lb://MY-FIRST-SERVICE` 이란?
  - naming service (여기선 discovery service)에 포함된 MY-FIRST-SERVICE 서비스에게 요청을 보내라는 뜻!

``` yml
spring:
  application:
    name: apigateway-service
  cloud:
    gateway:
      default-filters:
        - name: GlobalFilter
          args:
            baseMessage: Spring Cloud Gateway Global Filter
            preLogger: true
            postLogger: true
      routes:
        - id: first-service
          uri: lb://MY-FIRST-SERVICE # load balancer 설정 
          predicates: 
            - Path=/first-service/**
          filters:
            - CustomFilter
        - id: second-service
          uri: lb://MY-SECOND-SERVICE # load balancer 설정
      ...

```

### First, Second Service 를 각각 2개씩 가동시켜보기

<img width="800" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/a17a7ce7-b9a5-4be9-8bcf-46e6d58c802f"><br><br>

- 다음과 같이 Edit Configuration 버튼을 통해 port 번호를 지정한 새로운 인스턴스 생성할 수 있음.

<img width="791" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/002d6e1f-5bee-457f-b51c-478a1e49966c"><br><br>

- 결과적으로 이와 같이 first service와 second service에서 각각 두 개의 인스턴스(사용 가능한 availability zone이 2개)가 등록되었음을 확인할 수 있음. 

<img width="954" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/fbd780b4-6c96-4b96-a8bf-2ee9fd317d66"><br><br>

→ 그렇다면 두 개의 인스턴스 중 어느 인스턴스로 요청이 보내지는지 어떻게 확인할까?
- `server.port=0` 즉 랜덤 포트로 지정하고, instance id 설정해주기

```yml
server:
  port: 0
spring:
  application:
    name: my-first-service
eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka
  instance:
    instance-id: ${spring.application.name}:${spring.application.instance_id}:${random.value}
```

- 랜덤 아이디 생성 확인 가능

<img width="900" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/a6bf7f67-058e-4caf-9429-47caa295228a"><br><br>

- 랜덤 생성된 Port 번호를 확인하는 방법
  1. Environment 클래스를 주입받은 뒤, env.getProperty("local.server.port") 를 통해 포트 번호를 가져오기
  2. HttpServletRequest 클래스를 통해 request.getServerPort() 사용하기

``` java
@RestController
@RequestMapping("/first-service")
@Slf4j
@RequiredArgsConstructor
public class FirstServiceController {

    private final Environment env;

    @GetMapping("/check")
    public String check(HttpServletRequest request) {
        log.info("Server port={}", request.getServerPort());

        return String.format("Hi, there. This is a message from First Service on PORT %s"
                , env.getProperty("local.server.port"));
    }
}
```

- 다음과 같이 설정하면, 다음과 같이 **인스턴스가 돌아가면서 호출되는 것**을 확인할 수 있음.

<img width="472" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/ea4c2b27-8a47-4e85-8b28-e0f69e721bfa">
<img width="464" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/172ec4e5-45b5-467f-8181-f811e879c25d">


<br>

# Section 3. E-commerce Application
## 🐇 E-commerce 애플리케이션 개요 및 구성

### 애플리케이션 개요
<img width="850" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/4eb1df81-ed34-4871-9175-8c16f23d76af">

### 애플리케이션 구성
- 참고로 흑백 처리된 건 후속 강의에 이어서 하신다고.
<img width="850" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/4ffac5d7-99bf-4953-a436-595484eed119">

### 구성 요소
- Git Repository ; 마이크로서비스 소스 관리 및 프로파일 관리
- Config Server ; Git 저장소에 등록된 프로파일 정보 및 설정 정보
- Eureka Server ; 마이크로서비스 등록 및 검색
- API Gateway Server ; 마이크로서비스 부하 분산 및 서비스 라우팅
- Microservices ; 회원 MS, 주문 MS, 상품(카테고리) MS
- Queuing System ; 마이크로서비스 간 메시지 발행 및 구독

### API
- Catalog Service
  - GET  /catalog-service/catalogs : 상품 목록 제공
- User Service
  - POST /user-service/users : 사용자 정보 등록
  - GET  /user-service/users : 전체 사용자 조회
  - GET  /user-service/users/{user_id} : 사용자 정보, 주문 내역 조회
- Order Service
  - POST /order-service/users/{user_id}/orders : 주문 등록
  - GET  /order-service/users/{user_id}/orders : 주문 확인
