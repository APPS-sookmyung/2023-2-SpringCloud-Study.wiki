# Section 6. Users Microservice 마무리
written by. [Jisoo Oh](https://github.com/5jisoo)

## 🌿 JWT 생성

```java
    @Override
    protected void successfulAuthentication(HttpServletRequest request,
                                            HttpServletResponse response,
                                            FilterChain chain,
                                            Authentication authResult) throws IOException, ServletException {
        String username = ((User) authResult.getPrincipal()).getUsername();
        UserDto userDetails = userService.getUserDetailsByEmail(username);

        String token = Jwts.builder()
                .setSubject(userDetails.getUserId())
                .setExpiration(new Date(System.currentTimeMillis() +
                        Long.parseLong(env.getProperty("token.expiration_time"))))
                .signWith(SignatureAlgorithm.HS512, env.getProperty("token.secret"))
                .compact();

        response.addHeader("token", token);
        response.addHeader("userId", userDetails.getUserId());
    }
}
```

<img width="761" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/f057f62e-914b-4985-9dcd-5acde041bc64">

## 🌿 User Microservice - 테스트

<img width="764" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/a651b377-3bdb-4990-8686-f368cbe91b04">
<img width="752" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/97a6251d-05da-435e-b421-a1e56783ab05">
