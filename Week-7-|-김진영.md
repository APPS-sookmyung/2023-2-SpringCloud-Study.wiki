# Catalogs and Orders Microservice ~ Users Microservice2

## Orders Microservice
* 앞 내용과 비슷한 맥락.. 
* 까먹고 버전 일치를 안해주어서 run 에러가 발생했었으나 버전 맞춰 준 후 다시 실행했더니 문제없이 run 되었다

## Users Microservice 2 기능 추가 
* AuthenticationFilter.java 는 SpringSecurity를 이용한 로그인 요청 발생 시 작업을 처리해주는 Custom Filter 클래스 
    * UsernamePasswordAuthenticationFilter를 상속 
* try-catch문을 아래처럼 사용해야함 
    ```java
    @Override
    public Authentication attemptAuthentication(HttpServletRequest request,
                                                HttpServletResponse response) throws AuthenticationException {
        try{
            RequestLogin creds=new ObjectMapper().readValue(request.getInputStream(),RequestLogin.class);

            return getAuthenticationManager().authenticate(
                    new UsernamePasswordAuthenticationToken(creds.getEmail(),
                            creds.getPassword(),
                            new ArrayList<>())
            );

        }catch(IOException e){
            throw new RuntimeException(e);
        }

    }
    ```
* password는 db에 encrypted된 형태로 저장되어있으므로 encrypted 시켜서 비교해야함
    ```java
    //select pwd from users where email=?
    //db에 있는 pwd(encrypted) == input pwd(encrypted)를 비교해야함
    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception { //인증에 관련된 작업
        auth.userDetailsService(userService).passwordEncoder(bCryptPasswordEncoder); //변환 작업
    }
    ```

# 과제 
1. **아래와 같이 작성하면 문제가 생기는 이유**
```java
// 1번 post id에 맞는 Comment 리스트를 DB에서 꺼내옴.
List<Comment> commentList = commentRepository.findCommentsByPost(Post post);

List<CommentDto> commentDtoList = commentList.stream().map(
	comment -> {
			Member member = comment.getMember(); // 2번
			return new CommentDto(member.getNickname(), member.getProfile(), comment.getContent())
	}
).collect(Collectors.toList());
```
* 이 문제는 통상적으로 `N+1 문제`라 부릅니다
* N+1 문제? : 1번의 쿼리를 날렸을 때 의도하지 않은 N번의 쿼리가 추가적으로 실행되는 것 
* JPA repository를 활용해 인터페이스 메소드 호출(read)시 1:N (N:1) 관계를 가진 엔티티 조회 시 발생 
    * JPA Repository로 find 시 실행하는 첫 쿼리에서 하위 엔티티까지 한 번에 가져오지 않고 하위 엔티티를 사용할 때 추가로 조회하기 때문 
    * LAZY(지연 로딩)에서 JPQL에서 만든 SQL를 가지고 데이터를 조회 -> JPA에서 FETCH 전략을 가지지만 지연 로딩이기 때문에 추가 조회는 하지 않지만, 하위 엔티티를 가지고 작업하게 되면 추가 조회가 발생하기 때문에 N+1 문제가 발생

2. **문제 해결 방법**
1. FetchJoin 방법: 두 테이블을 JOIN하는 쿼리를 직접 작성해주는 방법
    * 그러나 번거롭게 쿼리문을 작성해야하고 1:N 관계가 2개 이상인 경우 사용이 불가능 
2. @EntityGraph(attributePahts={"같이 조회할 연관 엔티티명", ..})를 사용 
    * 1번의 방법과 동일하게 JPQL을 사용해 쿼리문을 작성하고 필요한 연관관계를 EntityGraph에 설정 
    * 아우터조인이 일어남 
    * 아래와 같이 수정하면 될 것 같음 
        ```java
        @EntityGraph(attributePaths={"comments"}
        @Query("select DISTINCT c from Comment c") 
        ``` 

* 참고글: https://dev-coco.tistory.com/165 
