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

## 과제 : gradle과 maven? 
Maven과 Gradle은 모두 빌드 관리 도구 (Build Tool)
1. Maven
* java 전용 프로젝트 관리 도구 
* Lifecycle 관리 목적 빌드 도구 
* Apache Ant의 대안으로 만들어짐 
* 오픈 소스 소프트웨어 
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/b528f0e2-3a40-4edb-9bd8-45395136b873)
* 사이클 : clean - validate - compile - test - package - verify - install - site - deploy
* 프로젝트 모델링: maven은 필요한 라이브러리를 pom.xml에 정의함 
* Maven은 정해진 라이프 사이클에 의하여 작업을 수행 + 전반적인 프로젝트 관리 기능 포함 
    * Build Tool + Project Management 
2. Gradle
* Maven을 대체할 수 있는 프로젝트 구성 관리 및 범용 빌드 툴. Ant Builder와 Groovy script를 기반으로 구축되어 기존 Ant의 역할과 배포 스크립의 기능을 모두 사용 가능. (스프링부트와 안드로이드에서 사용됨)
    * Groovy는 JVM에서 실행되는 스크립트 언어 
    * JVM에서 동작하지만 소스코드 컴파일할 필요가 없음 
    * Java 문법과 유사하여 빌드 처리를 관리할 수 있음  
* 빌드 속도가 Maven에 비해 10~100배 가량 빠름
* Java, C/C++, Python 지원 
* 특징
    1. 가독성이 좋음: 코딩에 의한 간결한 정의가 가능하므로 가독성이 좋음 
    2. 재사용에 용이: 설정 주입 방식(Configuration Injection)을 사용하므로 재사용에 용이 
    3. 구조적인 장점: Build script를 Groovy 기반의 DSL(Domain Spcific Language)를 사용하여 코드로서 설정 정보를 구성하므로 구조적인 장점이 있음 
    4. 편리함: Gradle 설치 없이 Gradle wrapper를 이용하여 빌드 지원
    5. 멀티 프로젝트: gradle은 멀티 프로젝트 빌드를 지원하기 위해 설계된 빌드 관리 도구 
    6. 지원: Maven을 완전 지원
3. Maven vs Gradle 
* 스크립트 길이와 가독성 면에서 gradle이 우세하다 
* 빌드와 테스트 실행 결과 gradle이 더 빠름 (gradle은 캐시를 사용하므로 테스트 반복 시 실행 결과 시간의 차이가 더 커짐)
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/d825743b-2fad-46c0-a4b2-48ae37da0d0f)
* 의존성이 늘어날 수록 스크립트 품질의 차이가 커짐
    * Maven은 멀티 프로젝트에서 특정 설정을 다른 모듈에서 사용하려면 상속 받아야하지만, gradle은 설정 주입 방식을 사용하므로 멀티 프로젝트에 적합하다



