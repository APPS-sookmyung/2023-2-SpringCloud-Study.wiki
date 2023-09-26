# Section 1. Service Discovery
## Spring Cloud Netflix Eureka

![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/d42b4bec-f95a-4289-a365-7712ea1e793b)


Eureka가 해주는 주된 역할? **Service Discovery!**
- 서비스 등록
- 서비스 검색

<br>

각 MicroService에 API를 요청하는 과정
1. 각 MicroService가 Eureka 서버에 등록 작업을 한다.
2. MicroService를 사용하고 싶은 Client는 Load Balancer 또는 Api Gateway를 사용하여 자신이 필요한 요청 정보를 전달함.
3. 그 요청 정보가 Service Discovery에 전달이 되어 필요한 서비스를 찾아줌.

## Eureka Service Discovery - 프로젝트 생성
- 서버 가동 확인!
<img width="900" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/0c800dee-7625-4c4e-9056-4452df3ebc4c">

- `application.yml` 파일 설정
```yml
eureka:
  client: # client 설정
    register-with-eureka: false # default = true : 현재 자신의 정보를 자신에게 등록하게 됨.
    fetch-registry: false # default = true
```

- 그 외에 Gradle 버전을 7.3으로 변경해주었음.
