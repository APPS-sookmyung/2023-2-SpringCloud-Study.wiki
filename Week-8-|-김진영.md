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

