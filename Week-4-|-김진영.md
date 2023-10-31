# Spring Cloud Gateway - Custom Filter 
* Mono: 스프링5에서 추가된 기능. 비동기 방식의 서버에서 단일값을 전달할때 사용. 
* 코드 
```java
@Component
@Slf4j
public class CustomFilter extends AbstractGatewayFilterFactory<CustomFilter.Config> {

    public CustomFilter(){ 
        super(Config.class);
    }

    @Override
    public GatewayFilter apply(Config config) {
        //Custom Pre Filter
        return (exchange, chain) ->{
          ServerHttpRequest request=exchange.getRequest(); //exchange를 통해 request와 response를 받아옴 
          ServerHttpResponse response=exchange.getResponse();

          log.info("Custom PRE filter: request id -> {}", request.getId());

          //Custom Post Filter
          return chain.filter(exchange).then(Mono.fromRunnable(()->{
              log.info("Custom POST filter: response id -> {}", response.getStatusCode());
          }));
        };
    }

    public static class Config{
        // Put the configuration properties
    }
}
```
# Spring Cloud Gateway - Global Filter
* 매번 .yml 파일에서 라우팅마다 지정해주는 것 대신 -> 공통적인 필터가 있다면 한번에 끝낼 수 있음
* 코드 
```java
@Component
@Slf4j
public class GlobalFilter extends AbstractGatewayFilterFactory<GlobalFilter.Config> {

    public GlobalFilter(){
        super(Config.class);
    }

    @Override
    public GatewayFilter apply(Config config) {
        //Custom Pre Filter
        return (exchange, chain) ->{
          ServerHttpRequest request=exchange.getRequest();
          ServerHttpResponse response=exchange.getResponse();

          log.info("Global Filter baseMessage: {}", config.getBaseMessage()); //config에서 정보를 받음 

          if (config.isPreLogger()){
              log.info("Global Filter Start: request id -> {}", request.getId());
          }
          //Custom Post Filter
          return chain.filter(exchange).then(Mono.fromRunnable(()->{
              if (config.isPostLogger()){
                  log.info("Global Filter End: response code -> {}", response.getStatusCode());
              }
          }));
        };
    }


    @Data //setter, getter 함수를 자동으로 만들어주기 위함
    public static class Config{
        // Put the configuration properties
        private String baseMessage;
        private boolean preLogger;
        private boolean postLogger;
    }
}

```
* 실행 시 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/49c78454-8ca3-4fe8-96d6-b7c427facdf5)
    * global filter 실행 후 종료 전에 custom filter (.yml에 여전히 라우팅마다 customfilter 지정을 해주었으므로) pre, post filter가 적용되고 종료됨. 
 
# Spring Cloud Gateway - LoggingFilter
* `Gateway Client` -> Gateway Handler -> Global Filter -> Custom Filter -> Logging Filter -> `Proxied Service` 
    * 순차적으로 실행이 됨 
    * 실행이 끝나면 역순으로 처리됨 
* ServerWebExchange: 서버의 request와 response를 사용할 수 있게 도와줌 
* GatewayFilterChain: 다양한 필터들을 연결하여 작업할 수 있게 해줌 
* 아래와 같이 실행되는 이유 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/f20da3d5-3c7d-4df0-a989-718e468a1645)
    * **Ordered.HIGHEST_PRECEDENCE**를 통해 지금 만든 필터(LoggingFilter)를 최고 우선순위로 잡았기 때문

# Spring Cloud Gateway - Eureka 연동 
1. Eureka Client 추가 (pom.xml, application.yml)
    * application.yml에서 uri를 lb:///MY-FIRST-SERVICE 의 형식(Eureka 콘솔에 보이는 방식)으로 바꾸어야함 
2. Eureka Server - Service 등록 확인 
* Eureka 서버에 서비스들이 등록된 모습   
    ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/b5b6a5ef-257c-4740-8294-1f6f88706804)
* 코드를 실행하다가 `java.net.UnknownHostException: failed to resolve 'DESKTOP-XXXXXXX' after 4 queries` 라는 에러가 발생하여 구글링해 해결했다. 
    * 모든 application.yml 파일에 eureka에 instance hostname을 설정하면 해당 에러가 해결된다. 
    * 도움이 된 링크: https://www.inflearn.com/questions/308523/unknownhostexception 
3. First Service, Second Service를 각각 2개씩 기동 
    * VM Options -> -Dserver.port=[다른포트] 
    * 등 다른 방법들도 존재.. 
    * 포트 번호를 random port(0)으로 설정 -> 포트 번호가 몇번으로 실행되는지 확인하기 위해 .yml에서 instance-id 설정, 그리고 /check를 통해 현재 환경변수를 통해 들어오는 서버 포트 정보를 가져와서 보여주도록 함 

# 섹션 3: E-commerce 애플리케이션 
* 3가지 micro services 존재 (catalog, user, order) 
* 애플리케이션 구성
    ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/83a3cf2f-4e63-4542-89fb-5a78eecbdab1)
* Git Repository: 마이크로서비스 소스 관리 및 프로파일 관리
* Config Server: Git 저장소에 등록된 프로파일 정보 및 설정 정보
* Eureka Server: 마이크로서비스 등록 및 검색
* API Gateway Server: 마이크로서비스 부하 분산 및 서비스 라우팅
* Microservices: 회원 MS, 주문 MS, 상품(카테고리) MS
* Queuing System: 마이크로서비스 간 메시지 발행 및 구독 

