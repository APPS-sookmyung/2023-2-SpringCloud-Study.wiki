# Section 5. Catalogs and Orders Microservice
Written By [Lucy Oh](https://github.com/5jisoo)

## ☁️ User Microserivce와 Spring Cloud Gateway 연동

### User Service와 API Gateway가 연결되지 않는 이유

> Users Service의 URI와 API Gateway의 URI가 다르기 때문.

실제로 Client가 요청할 때는 `http://IP:8000/user-service/health_check`로 요청을 함.

`user-service`라는 접두사가 붙었기에 정상적으로 user service라는 micro service로 요청이 전달이 되었으나, <br>
해당 url은 `/health_check` 가 아닌, `/user-service/health-check` 로 전달되는 것!

<br>

따라서 user service에서의 UserController를 다음과 같이 고쳐주면 정상 작동을 확인할 수 있음.

```java
@RestController
@RequestMapping("/")
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;
    private final Environment env;
    private final Greeting greeting;

    @GetMapping("/user-service/health_check")
    public String status() {
        return String.format("It's Working in User Service on PORT %s",
                env.getProperty("local.server.port"));
    }

   ....
}

```

<br>

- 정상 작동 확인

<img width="765" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/61c51169-5f9c-452b-ad50-8c5ece6e96ea">

## ☁️ Catalogs Microservice

<img width="449" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/9f57498a-7343-4c90-97ee-df74917c8308">

- User Microserivce와 동일하게 작성 후 확인