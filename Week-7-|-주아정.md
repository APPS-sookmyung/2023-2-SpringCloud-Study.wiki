# S5 ~ S6 : Users Microservice (~ Users Microservice - loadUserByUsername() 구현)
Written By [Ajeong Joo](https://github.com/ajung7038)


## ✨ MVC 패턴
- 따로 찾아본 기본적 내용들...
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/80907516/887a42d6-1ea2-42ee-9366-687b083f3577)
![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/80907516/813045a0-1e83-4b55-b8de-dc3f53814444)


- Model + View + Controller : 프로젝트 구성 요소를 세 가지 역할로 나눴다

- 컴포넌트(=모듈) : 재사용이 가능한 각각의 독립된 모듈

### 1. Model
- 애플리케이션의 정보, 데이터들의 가공과 관련된 컴포넌트이다

- Model에서 UI에 직접 접근할 수 없다

    -> Model과 User 분리

### 2. View
- 사용자 인터페이스 요소

- 데이터의 입·출력을 담당한다

    ->데이터를 받으면 화면에 표시하는 등의 역할 수행

### 3. Controller
- 데이터, 사용자 인터페이스 간 `다리` 역할

    -> 데이터 관련 이벤트 처리를 담당한다

## ✨ `@Controller` vs `@RestController`
### @Controller
- 주로 View를 반환하기 위해 사용

    -> Client의 요청으로부터 View 반환

- 데이터를 반환하는 경우 `@ResponseBody` 애노테이션을 활용하면 Controller에서 Json 형태로 데이터 반환이 가능하다

- 컨트롤러를 통해 객체를 반환할 때 일반적으로 `ResponseEntity`로 감싸서 반환한다

>
```java
@Controller
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @GetMapping(value = "/users")
    public @ResponseBody ResponseEntity<User> findUser(@RequestParam("userName") String userName){
        return ResponseEntity.ok(userService.findUser(user));
    }
}
```

### @RestController

>
```java
@Controller
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

	@GetMapping(value = "/users")
    public User findUser(@RequestParam("userName") String userName){
        return userService.findUser(user);
    }

    @GetMapping(value = "/users")
    public ResponseEntity<User> findUserWithResponseEntity(@RequestParam("userName") String userName){
        return ResponseEntity.ok(userService.findUser(user));
    }
}
```

- User 객체 그대로 반환 -> 클라이언트가 예상하는 HttpStatus를 설정해줄 수 없다

- 객체를 상황에 맞는 ResponseEntity로 감싸서 반환해주는 것 (User 객체 반환 -> User을 ResponseEntity로 감싸기)

### `@RequestParam`
- 파라미터 이름으로 바인딩

    -> HTTP 요청 파라미터를 @RequestParam으로 받는다

>
```java
@PostMapping("/save")
public String save(@RequestParam("username") String username, @RequestParam("age") int age, Model model) {
    ...
}
```

### @RequestMapping("/주소")
- 컨트롤러에서 기본적으로 받아야 할 이름 처리

# S6
## ✨ UsernamePasswordAuthenticationFilter

- 강의에서는 두 가지 메소드 오버라이딩

### 1. attemptAuthentication

- 사용자의 요청 정보가 `RequestLogin`이라는 클래스로 들어온다

- Post 형태로 전달되는 것은 Request 파라미터로 받을 수 없기 때문에 inputStream으로 처리해주면 수작업으로도 데이터 처리가 가능하다

- `new UsernamePasswordAuthenticationToken()` : 이메일과 패스워드를 가지고

### 2. successfulAuthentication

## ✨ getAuthenticationManager

- 인증 처리 담당 매니저

- 사용자가 입력했던 값을 username, password, authentication, token으로 바꿔서 getAuthenticationManager에 넘기면 id와 패스워드를 알아서 비교해준다

## ✨ configure (두 가지 오버라이딩)

1. `HttpSecurity http` 파라미터 : 권한 관련 부분

2. `AuthenticationManagerBuilder auth) 파라미터 : 인증 관련 부분

### auth.userDetailsService()


- 사용자가 전달했던 UserName과 Password 두 개를 가지고 로그인 처리를 해준다