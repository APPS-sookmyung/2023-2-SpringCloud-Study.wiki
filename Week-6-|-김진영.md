# 섹션 5. Catalogs and Orders Microservice

## Users Microservice - 사용자 조회 
* apigateway의 application.yml에 해당 코드 추가 
    * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/8d16f850-f07c-4ed9-87ca-c3daa016aa3f)
    * load balancer 이름은 USER-SERVICE
    * /user-service/** 로 포워드 시킨다 
* API Gateway를 따로 호출했을 때 404 에러가 뜸 
    * 이유: Users Service의 URI와 API Gateway의 URI가 다름 
    * 코드에 @GetMapping("/health_check")로만 되어있기 때문에 못 찾는 것 -> Not Found! 
    * 해결방법: /user-service라는 값만 넣어주면 됨 
         * ![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/65723420/b8a287e1-8e13-47cc-9f89-031a8baf5733)
* @GetMapping 새로운 함수를 만들어 `ResponseEntity` 형식으로 return
    ```java
    @GetMapping("/users")
    public ResponseEntity<List<ResponseUser>> getUsers(){
        Iterable<UserEntity> userList= userService.getUserByAll();

        List<ResponseUser> result=new ArrayList<>();
        userList.forEach(v->{
            result.add(new ModelMapper().map(v, ResponseUser.class));
        });

        return ResponseEntity.status(HttpStatus.OK).body(result);
    }
    ```
* 매개변수에 `@PathVariable("userId")`라고 지정하면 만약 매개변수 userId가 전달되지 않더라도 pathvariable에 들어온 {userId}를 자동으로 가져옴 
    ```java
    @GetMapping("/users/{userId}")
    public ResponseEntity<ResponseUser> getUser(@PathVariable("userId") String userId){
        UserDto userDto= userService.getUserByUserId(userId);

        ResponseUser returnValue = new ModelMapper().map(userDto, ResponseUser.class);

        return ResponseEntity.status(HttpStatus.OK).body(returnValue);
    }
    ```

## Catalogs Microservice 
* User Microservice 내용과 거의 동일함 