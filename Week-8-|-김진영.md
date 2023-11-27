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

