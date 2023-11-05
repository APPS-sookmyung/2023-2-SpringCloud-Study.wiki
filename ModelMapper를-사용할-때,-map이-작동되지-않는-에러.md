Written by. [Lucy Oh](https://github.com/5jisoo)

## 문제 상황

해당 service 클래스 메소드 실행 과정에서 mapper를 사용하여 userDto를 userEntity로 매핑해주는 동작이 수행되지 않음을 확인함.

```java
    @Override
    public UserDto createUser(UserDto userDto) {
        userDto.setUserId(UUID.randomUUID().toString());

        ModelMapper mapper = new ModelMapper();
        mapper.getConfiguration().setMatchingStrategy(STRICT);
        UserEntity userEntity = mapper.map(userDto, UserEntity.class);
        userEntity.setEncryptedPwd("encrypted password");

        userRepository.save(userEntity);

        return null;
    }
```

<br>

- 디버깅 결과 다음과 같이 userDto까지는 잘 전달되지만 정작 UserEntity에 매핑이 되지 않는 모습 발견
<img width="887" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/0f5f9e0c-bb38-4552-a243-02a90063da8e">

## 해결
userDto에 있는 데이터가 UserEntity에 옮겨지지 않았다는 점에서 map 메서드 내부에서 Setter 사용이 필요하진 않을까 추측함. <br>
→ 그래서 Setter가 포함된 `@Data`를 UserEntity위에 추가해주었더니 작동함.
- Entity의 모든 변수에 Setter 사용이 유지보수를 어렵게 한다고 생각하기에.. 로직상 필요한 변수에만 `@Setter`를 추가해주었는데 이게 역효과가 남.


