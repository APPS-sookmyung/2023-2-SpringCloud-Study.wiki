# Section 4. Users Microservice
Written By [Lucy Oh](https://github.com/5jisoo)

## 🌱 Users Microservice 개요
### Users Microservice 구성
  - 신규 회원 등록
  - 회원 로그인 
  - 상세 정보 확인
  - 회원 정보 수정/삭제
  - 상품 주문
  - 주문 내역 확인
<img width="400" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/d3eb141d-7064-4151-92f0-73803a6bd6c5"/>

###  전체 API
<img width="850" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/a8d9ecae-98c4-4c7e-90bf-a15ce54557f2"/>

## 🌱 Users Microservice - welcome() 메소드

### 접속 테스트

- application.yml
```yml
server:
  port: 0 # random port
spring:
  application:
    name: user-service
eureka:
  instance:
    instance-id: ${spring.application.name}:${spring.application.instance_id:${random.value}}
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka
```

<br>

- UserController
```java
    @GetMapping("/health_check")
    public String status() {
        return "It's Working in User Service";
    }
```

<br>

- `/health_check` 를 실행하면 다음과 같은 화면 확인 가능: 정상 실행 확인!
  - **eureka에서 port 번호 확인** 후 /health_check 실행하면 됨

<img width="600" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/b0cc7ca3-e4d6-458e-b6d2-909372e905e1">

### Environment 객체를 사용하여 yml 파일의 값 가져오기

- yml 파일에 다음과 같이 값 설정
```yml
greeting:
  message: Welcome to the Simple E-commerce.
```

```java
@RestController
@RequestMapping("/")
@RequiredArgsConstructor
public class UserController {
    private final Environment env;

    @GetMapping("/welcome")
    public String welcome() {
        return env.getProperty("greeting.message");
    }
}
```

<br>

- 다음과 같이 값 확인 가능
<img width="600" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/1ff8455c-61aa-46c0-9fb2-94e49fe7418c">


### @Value 를 사용하여 값을 가져오기

- `Greeting.java` 파일 생성
  - `@Component`를 통해 Bean으로 등록하여 사용함.
```java
@Component
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Greeting {
    @Value("${greeting.message}")
    private String message;
}
```

<br>

- `UserController` 메소드 추가

```java
@RestController
@RequestMapping("/")
@RequiredArgsConstructor
public class UserController {
    private final Greeting greeting;

    @GetMapping("/welcome2")
    public String welcome2() {
        return greeting.getMessage();
    }
}
```

<br>

- 작동 확인 가능
<img width="600" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/95ce78f8-9d81-4854-8e40-bb6d253249e2">

## 🌱 Users Microservice - H2 DB 연동

- DB는 따로 버전 조정 없이 수동으로 생성해줌
<img width="500" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/eabcff88-28aa-48e6-bd40-c9c5984d0fcb">

<br>

- 다음과 같이 접속 가능
<img width="500" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/517d5784-6709-408f-a20c-9deca614fed9">

## 🌱 Users Microservice - JPA

- 회원 가입용 req dto를 생성함
  - `@NotNull`과 `@Size`를 사용하여 Validation을 설정함
```java
@Data
public class RequestUser {
    @NotNull(message = "Email cannot be null")
    @Size(min = 2, message = "Email not be less than two characters")
    @Email
    private String email;

    @NotNull(message = "Name cannot be null")
    @Size(min = 2, message = "Name not be less than two characters")
    private String name;

    @NotNull(message = "Password cannot be null")
    @Size(min = 8, message = "Password must be greater or equal than 8 characters")
    private String pwd;
}
```

## 🌱 Users Microservice - Spring Security 연동

- UserServiceApplication에서 다음과 같이 BCryptPasswordEncoder를 Bean으로 등록함.

```java
@SpringBootApplication
@EnableDiscoveryClient
public class UserServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }

    @Bean
    public BCryptPasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

<br>

- 다음과 같이 사용하면 암호화된 pwd를 db에 저장할 수 있게 됨.
```java
userEntity.setEncryptedPwd(passwordEncoder.encode(userDto.getPwd()));
```

<img width="719" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/75719d7c-fec5-4060-9dbc-de6a76d28834">


## 🌱 이번주 과제: gradle과 maven에 대해서

### Maven
프로젝트를 진행하면서 사용하는 수많은 라이브러리들을 관리해주는 도구

장점
- 라이브러리들과 연관된 라이브러리들까지 거미줄처럼 모두 연동이 되어 관리가 됨.
- 네트워크를 통해 연관된 라이브러리까지 같이 업데이트를 해주기 때문에 사용이 편리함.

단점
- XML 사용으로 인한 표현의 어려움!! 가독성이 좋지 않음.
- 상속구조를 이용

### Gradle
Gradle은 Groovy를 이용한 빌드 자동화 시스템.
- Groovy? JVM에서 실행되는 스크립트 언어.
- 빌드? 소스 코드에 의존성을 추가하여 실행 가능한 jar나 war로 패키징을 해주는 것을 빌드라고 함.
  - 여기서 Gradle이 코드 실행, 빌드, 라이브러리 관리, 테스팅 등을 진행해줌.
- 왜 유연할까? 
  - 동적으로 실행 가능.
  - 추가적인 로직을 작성하고 싶을 때 스크립트 로직을 직접 작성하는 것도 가능함.
  - Plugin 호출 가능
