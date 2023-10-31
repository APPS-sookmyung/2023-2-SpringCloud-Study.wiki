# Section 2. API Gateway Service
Written By [Lucy Oh](https://github.com/5jisoo)
## 🐇 Spring Cloud Gateway - Custom Filter 적용
### 등록하는 법

다음과 같은 CustomFilter 클래스를 생성시킵니다.
- 필수적으로 AbstractGatewayFilterFactory 클래스를 상속받아야 합니다.
- apply() 메소드를 상속받아 구현합니다. : apply에서 작업하고 싶은 내용을 작성하면 됨.
  - lambda함수의 매개변수로 exchane와 chain 객체를 전달 받음.
  - exchange로부터 서버 객체의 req, res를 받아올 수 있음.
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

- 포스트맨 테스트
<img width="558" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/92d986e0-0c3e-4f56-a931-e9f219d9ac2a">

- 로깅 확인
<img width="793" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/153a176e-4460-4f03-ac60-1d15328fa854">

## 🐇 Spring Cloud Gateway - Global Filter

## 🐇 Spring Cloud Gateway - Logging Filter

## 🐇 Spring Cloud Gateway - Load Balancer


# E-commerce 애플리케이션

## 🐇 E-commerce 애플리케이션 개요 및 구성