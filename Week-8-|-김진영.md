# User Microservice

## routes 정보 변경 
* application.yml 아래와 같이 변경 
    ```
        - id: user-service
          uri: lb://USER-SERVICE
          predicates:
            - Path=/user-service/login
            - Method=POST
          filters:
            - RemoveRequestHeader=Cookie
            - RewritePath=/user-service/(?<segment>.*), /$\{segment}
        - id: user-service
          uri: lb://USER-SERVICE
          predicates:
            - Path=/user-service/users
            - Method=POST
          filters:
            - RemoveRequestHeader=Cookie
            - RewritePath=/user-service/(?<segment>.*), /$\{segment}
        - id: user-service
          uri: lb://USER-SERVICE
          predicates:
            - Path=/user-service/**
            - Method=GET
          filters:
            - RemoveRequestHeader=Cookie
            - RewritePath=/user-service/(?<segment>.*), /$\{segment}
    ```
    * 이러한 형식의 uri가 들어올 경우 각각을 처리해줌 
    * user-service에 요청되는 정보값을 그대로 전달하지 않고 uri 값을 다시 작성하는 형태(RewritePath)로 바꿔서 보냄 
    * 따라서 위와 같이 수정하면 `http://127.0.0.1:50000/user-service/login`이라 호출 안해도 됨 -> `http://127.0.0.1:50000/login` 이렇게 호출해도 됨! 
* 처음에 그냥 localhost에서 주소를 접속했더니 403 forbidden error가 발생하여 조금 헤맸는데, 아래와 같이 localhost가 아닌 내 ip (WebSecurity.java에서 hasIpAddress() 로 내 IP로만의 접속을 허용했으므로)로 접속해야한다! 
    ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/ae713397-c9ca-450b-b6eb-bcf6700dc465)
* 그리고 POST로 /users 해서 회원을 추가할때 강사님처럼 localhost가 아니라 내ip:port번호/users 이렇게 해야 회원가입이 제대로 되고 아니면 403 에러가 뜬다..
* 게다가 /login을 할때 마찬가지로.. `AuthenticationFilter.java`에서 아래와 같이 주석처리를 하지 않으면 돌아가지 않는다 
    ```java
    @Override
    protected void successfulAuthentication(HttpServletRequest request,
                                            HttpServletResponse response,
                                            FilterChain chain,
                                            Authentication authResult) throws IOException, ServletException {
       //super.successfulAuthentication(request, response, chain, authResult);
    }
    ```
* `http://192.168.0.4:8000/user-service/login` 로 접속해도 똑같이 성공한다 
* 디버그 모드를 사용하여 아래와 같이 22번 줄에 중단점을 걸어놓고 디버그를 해보았다 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/40786fa6-075a-4496-81ef-e9d5f10bf2a7)
    * creds에 어떤 값들이 들어가있는지 확인이 가능하다 

## 로그인 처리 과정 
* /login api는 직접 등록하지 않았지만 Spring Security가 기본으로 제공해주는 api임 
* 과정
    1. SpringBootApplication이 기동되면서 @Configuration에 관련되어있는 클래스들이 메모리에 올라감(bean으로 등록)
    2. (breaking point) RequestLogin 모델 클래스로 바꿈 
        * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/c57eb480-97bb-4a91-ab84-caf62a2a405f)
    3. loadUserByUsername()로 이동 
        * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/da3a3230-7dc8-4dc5-8a31-87c8f6a9c8ce)
        * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/417532b5-5986-4709-8598-cc5109d3d8e3)
        * User(SpringSecurity에 있는 User라는 것을 사용) 모델이 만들어짐 
            ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/f469fe46-d240-4668-8a32-697f6a3b1c28)

        * log.debug를 통해 사용자가 입력했던 email 정보를 debug console에서 확인 가능했다
            ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/ca7ca468-abe9-46bc-b620-9a16101845ea)
    4. 다음으로 successfulAuthentication에서 토큰을 줘야함 -> 유저id로 토큰을 만들고자 함 (유저email을 가져오기 위해 getUserDetailsByEmail()을 통해 실제 값을 db에서 가져오고자 함)
        * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/1820e7c3-5573-4e26-9c17-fc4a70f483da)

## 로그인 성공 처리 
* 토큰등록 : jsontoken 라이브러리 사용 
    * application.yml에 expiration_time과 secret을 추가 
        ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/7fb8e4f0-afce-4149-b31c-2e717ef735ef)
    * 60초*60분*24 = 하루 => 하루 * 1000 = 하루짜리 토큰이 만들어짐 (8640000)
    * successfulAuthentication을 아래와 같이 수정 
 ```java
    @Override
    protected void successfulAuthentication(HttpServletRequest request,
                                            HttpServletResponse response,
                                            FilterChain chain,
                                            Authentication authResult) throws IOException, ServletException {
       String userName= ((User)authResult.getPrincipal()).getUsername();
       UserDto userDetails=userService.getUserDetailsByEmail(userName);

       //토큰 생성
        String token= Jwts.builder()
                .setSubject(userDetails.getUserId())
                .setExpiration(new Date(System.currentTimeMillis()+
                        Long.parseLong(env.getProperty("token.expiration_time")))) //현재 시간과 더함
                .signWith(SignatureAlgorithm.HS512,env.getProperty("token.secret")) //암호화
                .compact();

        response.addHeader("token",token);
        //제대로 전달되었는지 userId를 헤더에 전달하여 확인
        response.addHeader("userId",userDetails.getUserId());
    }
```
* 디버그한 결과, 해당 breaking point에서 token이 생성된 것을 확인 가능 
        ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/58f8d8d0-82c8-4510-8d9a-2628c422c669)
* postman에서 token 정보가 들어온 것도 확인 가능
        ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/c4f0ecd9-b007-4ba8-8624-c2942f02c1eb)
### JWT 처리 과정 
* 전통적인 인증 시스템 
    ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/c1b1bfca-4134-4eb7-8351-570688ff558b)
    * 문제점 
        1. 세션과 쿠키는 모바일 애플리케이션에서 유효하게 사용할 수 없음 (공유 불가)
            * 모바일 애플리케이션은 웹 브라우저 방식이 아니라 별도의 실행환경을 가지고 있기 때문 
            * ex. React(자바스크립트)와 Java(자바)는 세션 공유가 되지 않는다 
        2. 렌더링된 HTML 페이지가 반환되지만, 모바일 애플리케이션에서는 JSON(or XML)과 같은 포맷 필요 
* Token 기반 인증 시스템 : JWT도 여기에 속함 
    ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/1a23d639-d3c3-4275-b783-ae500d932f26)
    * 전통적인 인증 시스템과 달리 (2)에서 `token`을 보내줌 
    * token을 받은 client는 추가적인 요청을 함 (토큰이 있다 == 권한이 있다) 
    * token을 받은 서버는 이를 가지고 추가적인 요청 작업을 처리 
* JWT(JSON Web Token)
    * 인증 헤더 내에서 사용되는 토큰 포맷
    * 두 개의 시스템끼리 안전한 방법으로 통신 가능 
    * jwt.io라는 사이트에서 postman에서 확인했던 token을 넣어주면 부여했었던 userId값을 확인 가능함 
        ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/36901995-9823-4583-aff2-1a64c9dfba71)
    * 장점
        * 클라이언트 독립적인 서비스(stateless): 독립적으로 client와 통신할 수 있는 방법이 생김 
        * CDN: Contents Delivery Network -> 중간 단계(캐시 서버)에서 캐시서버와도 인증처리가 가능 
        * No Cookie-Session (No CSRF, 사이트간 요청 위조): 요청 정보 자체가 위조될 수 있는 환경의 가능성이 현저히 적어짐 
        * 지속적인 토큰 저장: 토큰 값을 다양한 형태로 저장 가능 
            * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/181b5fa9-51bd-4c9c-9a23-fec396622b9b)
            * 서버 안에 세션 공유를 따로 하지 않더라도 발급되었던 JWT를 데이터베이스에 보관
            * Server 1에서 발급되어진 token을 Server 3에서 요청한다면 사용가능 -> 세션 간의 공유가 가능해진다 

## AuthorizationHeaderFilter 추가 
* AuthorizationHeaderFilter 코드 
    ```java
    //과정: login -> token 반환받음 -> 클라이언트에서 users 요청(with token)
    //-> header(include token) 서버측에서 token이 맞는지 확인
    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) ->{
            ServerHttpRequest request=exchange.getRequest(); //요청 정보
            //사용자가 헤더에 로그인을 했을때 받았던 토큰을 전달해주는 코드 작성
            //사용자가 전달한 헤더에 authorization 정보가 포함되었는지 확인
            if (!request.getHeaders().containsKey(HttpHeaders.AUTHORIZATION)){
                return onError(exchange,"no authorization header", HttpStatus.UNAUTHORIZED);
            }
            //헤더에 authorization 정보가 있으면 가져옴
            String authorizationHeader = request.getHeaders().get(HttpHeaders.AUTHORIZATION).get(0);
            //token을 가져와서 Bearer을 빈 문자열("")로 변경하고 나머지를 token으로 인식
            String jwt= authorizationHeader.replace("Bearer","");

            //만약 유효하지 않은 token이라면 에러 메시지 출력 
            if (!isJwtValid(jwt)){
                return onError(exchange,"JWT token is not valid", HttpStatus.UNAUTHORIZED);
            }

            return chain.filter(exchange); //통과라는 메시지 return
        };
    }

    private boolean isJwtValid(String jwt) {
        boolean returnValue=true;

        String subject=null;
        try{
            subject= Jwts.parser().setSigningKey(env.getProperty("token.secret")) //token.secret을 가지고 복호화
                    .parseClaimsJws(jwt).getBody()//문자형 token으로 parsing
                    .getSubject(); //그 안에서 subject만 추출
        }catch(Exception ex){
            returnValue=false;
        }

        //정상적인 subject인가
        if (subject ==null || subject.isEmpty()){
            returnValue=false;
        }
        return returnValue;
    }

    // mono, flux 는 spring WebFlux(MVC가 아님! spring 5.0에서 추가됨)에서 나온 개념
    // 클라이언트 요청이 왔을때 반환시켜주는 데이터 타입
    //단일값이면 mono, 여러 값이면 flux 사용
    //webflux에서는 servlet 개념을 사용하지 않음
    private Mono<Void> onError(ServerWebExchange exchange, String err, HttpStatus httpStatus) {
        ServerHttpResponse response= exchange.getResponse();
        response.setStatusCode(httpStatus);

        log.error(err);
        return response.setComplete();
    }
    ```
* 아래와 같이 apigateway-service application.yml에서 GET방식의 모든 user-service 호출에 대해서 AuthorizationHeaderFilter를 추가 
    * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/0a9380e1-da62-4012-ba3c-d7f0da15eb97)
### 테스트 
* 아래와 같이 request를 보내면 AuthorizationHeaderFilter에 의해서 401 에러 (권한이 없다)를 보냄 
    * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/df267010-0831-41e1-8a09-5e67dd8fc262)
    * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/323ee1a2-104e-4b05-8eab-7584e7c9f7cb)
* 하지만 login 후 받는 token 정보를 Authorization에 담아서 보내면 
    * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/d7f447a5-8b01-43ce-aa20-ada5d02b5a90)
    * 디버깅 시 authorizationHeader에 token이 전달된것을 확인 가능 
        * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/3c6c53ae-9eb8-4814-9d27-67e33d76abf9)



