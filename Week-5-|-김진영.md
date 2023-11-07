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





