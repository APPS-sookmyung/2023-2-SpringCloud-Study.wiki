# User MicroService 

## 개요 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/0c09cc43-4b67-4380-ac13-dfaf7f9f3621)

## 프로젝트 생성/ welcome() 메소드
* welcome message를 가져오기 
    1. application.yml 이용한 방법
    2. 직접 String으로 넘겨주는 방법
    3. @Value를 사용하여 넘겨주는 방법 
        ```java
        package com.example.userservice.vo;

        import lombok.AllArgsConstructor;
        import lombok.Data;
        import lombok.NoArgsConstructor;
        import org.springframework.beans.factory.annotation.Value;
        import org.springframework.stereotype.Component;

        @Component
        @Data //setter, getter 따로 만들고 싶지 않을 때 추가
        @AllArgsConstructor
        @NoArgsConstructor //디폴트 생성자 만들어줌
        public class Greeting {
           @Value("${greeting.message}")
           private String message;
        }
        ```
## H2 데이터베이스 연동 
* h2.console.settings.web-allow-others를 true로 하면 외부에서의 접속을 허용한다는 뜻 
* 에러 해결: h2 2점대 버전으로 test connection을 실행했으나 test 실패라는 에러가 떴었다. 
    * `1.3.176` 버전으로 다운그레이드하여 실행했다니 test connection이 성공했다 

## 회원가입 (사용자 추가)
* modelmapper 
    * userDto를 UserEntity class로 바꿔서 새로운 UserEntity 객체 생성 가능 
        ```java
        ModelMapper mapper= new ModelMapper();
        mapper.getConfiguration().setMatchingStrategy(MatchingStrategies.STRICT);
        UserEntity userEntity= mapper.map(userDto, UserEntity.class);
        userEntity.setEncryptedPwd("encrypted_password");
        ```
* postman으로 POST 요청을 보낸 결과 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/9f475373-b0c2-4d04-a618-1909b677a088)
* table 자동 생성을 위해 datasource를 application.yml에 추가해야함! 

## Spring Security 연동 
* Spring Security 라이브러리 : Authentication + Authorization 기능을 가지고 있음 
    1. 애플리케이션에 spring security jar을 dependency에 추가
    2. WebSecurityConfigurerAdapter를 상속받는 Security Configuration 클래스 생성
    3. Security Configuration 클래스에 @EnableWebSecurity 추가
    4. Authentication -> configure(AuthenticationManagerBuilder auth) 메서드를 재정의
    5. Password encode를 위한 BCrpytPasswordEncoder 빈 정의
    6. Authorization -> configure(HttpSecurity http) 메서드를 재정의 
* http.header().frameOptions().disable() 추가하지 않으면 h2-console 접근 안됨! 
    * 이유: 프레임별로 데이터가 나누어져있기 때문에 무시하도록 해야함
* @Autowired는 사용자에 의해서 인스턴스가 만들어지는 것이 아니라 스프링의 컨텍스트가 자동으로 등록할 수 있는 빈들을 찾아 메모리에 객체를 생성해주는 것임 
    * BCryptPasswordEncoder는 생성한 적이 없음 -> @Autowired 사용할 수 없음 
    * 따라서 (타입이 같도록 하여) 빈으로 직접 등록시켜야 함 

