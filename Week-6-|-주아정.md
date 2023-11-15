# S5 : Catalogs and Orders Microservice (1)
Written By [Ajeong Joo](https://github.com/ajung7038)

## ✨ Gateway 연동
### 포트 번호 연동
- return 값에 String.format("~ $s", env.getProperty("local.server.port"));

- 랜덤 포트로 할당되어진 값을 가져올 수 있다

### application.yml
- routes: uri: lb://[유레카에 등록되어 있는 이름 값]

- lb : 로드밸런싱 작업을 위해 설정함

>
```java
predicates: #조건식
  - Path=/user-service/**
```

- `user-service` 정보가 들어오면 전부 uri (여기서는 `lb://USER-SERVICE)으로 포워딩 시켜달라고 요청

### 오류
- 8000번 포트인 apigateway-service에서 user-service로 포워딩시키려 했더니 에러가 났다

1. 열려있는 `http://localhost:11166/health_check` 정상 작동

2. 그러나 `http://localhost:8000/user-service/health_check` => 404 에러

    -> gateway를 통해 user-service 포워딩, health_check로 넘어가려 함

=> User Service의 URI와 API Gateway의 URI가 다르기 때문에 이러한 현상이 생긴다!

    -> User Service 에서는 @GetMapping 으로 `/health_check`를 받고, API Gateway에서는 `user-service/health_check` 값을 넘겨준다

    -> @GetMapping 값을 "/user-service/health_check"로 변경해주면 해결 완료

## ✨ Microservice - 사용자 조회
### `@JsonInclude(JsonInclude.Include.NON_NULL)`
- null은 버리고 데이터 값이 있는 것만 전달하는 애노테이션

### `@PathVariable("userId")`
- getUser로 userId 값을 받아 사용자를 조회한다고 했을 경우 그냥 String 값을 받아오게 되면 이름이 일치하지 않았을 경우 오류가 날 위험이 있다

- 이름이 다르다 할지라도 매개변수로 들어왔던 UserId 값을 원하는 변수명으로 지정이 가능하다

- 매개변수 앞에 달아줄 것

>
```java
@PathVariable("userId") String userId)
```

- 참고 : 503 에러는 정상적으로 갱신이 안 될 경우 발생하는 에러이기 때문에 새로고침을 한 번 해주면 된다

## ✨ 데이터 직렬화

- Serializable 인터페이스 구현

>
```java
// ex)
public class CatalogEntity implements Serializable { }
```

## ✨ DTO
- Data Transfer Object

- 계층 간 데이터 교환을 위해 사용하는 객체 (자바 빈)

- MVC 패턴에서 Controller는 View와 도메인 Model의 데이터를 주고 받을 때 별도의 DTO를 주로 사용한다

## ✨ data.sql
- 초기 기동과 동시에 data.sql 파일 안 데이터 자동 생성

## ✨ annotation
### createAt
- h2 db에서 현재 날짜를 현재 시간에 갖고 오기 위한 함수 호출 방법

- createAt 함수에 현재 데이터가 들어온다

>
```java
@Column(nullable = false, updatable = false, insertable = false) // 초기 인서트 X, 자동 생성
@ColumnDefault(value = "CURRENT_TIMESTAMP") // h2 DB에서 현재 날짜를 현재 시간에 갖고 오기 위한 함수를 호출하기 위한 방법
private Date createdAt;
```

### @ Id
- @Id

- @GeneratedValue 달기

    -> (strategy = GenerationType.IDENTITY) // id 중복 값 허용 X

### @ Column
- nullable = false

- length = 120

- unique = true

## ✨ 질문
### 1. UserDto
- userEntity를 그냥 전달할 수는 없나요?

- 왜 userDto가 반환값인가요?

>
```java
// user-service -> userServiceImpl.java
public UserDto getUserByUserId(String userId) {
	...
	UserDto userDto = new ModelMapper().map(userEntity, UserDto.class);
}
```

- (헷갈려서 다시 적어보는) DTO : 계층 간 데이터 교환을 위해 사용하는 객체

- 거쳐서 가는 건가...

### 2. setOrders 함수

>
```java
userDto.setOrders(orders);
```

- userDto에 존재하지 않던데... (기본 제공 함수?)

### 3. 자바 데이터 직렬화
- 알아서 찾아볼 것

- 직렬화가 필요한 순간?

### 4. CrudRepository 찾아볼 것
### 5. `@RestController` 찾아볼 것


## ✨ 참고 자료
https://wildeveloperetrain.tistory.com/49

https://velog.io/@modsiw/Spring-DTO%EB%9E%80