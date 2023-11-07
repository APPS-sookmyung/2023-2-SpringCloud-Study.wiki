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

