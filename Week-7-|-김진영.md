# Catalogs and Orders Microservice ~ Users Microservice2

## Orders Microservice
* 앞 내용과 비슷한 맥락.. 
* 까먹고 버전 일치를 안해주어서 run 에러가 발생했었으나 버전 맞춰 준 후 다시 실행했더니 문제없이 run 되었다

## Users Microservice 2 기능 추가 
* AuthenticationFilter.java 는 SpringSecurity를 이용한 로그인 요청 발생 시 작업을 처리해주는 Custom Filter 클래스 
    * UsernamePasswordAuthenticationFilter를 상속 
* try-catch문을 아래처럼 사용해야함 
    ```java
    @Override
    public Authentication attemptAuthentication(HttpServletRequest request,
                                                HttpServletResponse response) throws AuthenticationException {
        try{
            RequestLogin creds=new ObjectMapper().readValue(request.getInputStream(),RequestLogin.class);

            return getAuthenticationManager().authenticate(
                    new UsernamePasswordAuthenticationToken(creds.getEmail(),
                            creds.getPassword(),
                            new ArrayList<>())
            );

        }catch(IOException e){
            throw new RuntimeException(e);
        }

    }
    ```
* password는 db에 encrypted된 형태로 저장되어있으므로 encrypted 시켜서 비교해야함
    ```java
    //select pwd from users where email=?
    //db에 있는 pwd(encrypted) == input pwd(encrypted)를 비교해야함
    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception { //인증에 관련된 작업
        auth.userDetailsService(userService).passwordEncoder(bCryptPasswordEncoder); //변환 작업
    }
    ```

