# Section 1. Service Discovery
Written By [Lucy Oh](https://github.com/5jisoo)
## 📹 Spring Cloud Netflix Eureka

![image](https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/d42b4bec-f95a-4289-a365-7712ea1e793b)


Eureka가 해주는 주된 역할? **Service Discovery!**
- 서비스 등록
- 서비스 검색

<br>

각 MicroService에 API를 요청하는 과정
1. 각 MicroService가 Eureka 서버에 등록 작업을 한다.
2. MicroService를 사용하고 싶은 Client는 Load Balancer 또는 Api Gateway를 사용하여 자신이 필요한 요청 정보를 전달함.
3. 그 요청 정보가 Service Discovery에 전달이 되어 필요한 서비스를 찾아줌.

## 🪴 Eureka Service Discovery - 프로젝트 생성
- `netflix-eureka-server`를 추가.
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

## 🖥️ User Servcie - 프로젝트 생성
- `lombok`, `spring-web`, `devtools`, `netflix-eureka-client`를 추가.
- `USER-SERVICE` 라는 micro service가 등록되었음을 확인할 수 있음. 
  - 경고 메세지는 무시해도 좋음.
<img width="950" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/273ad560-384d-41a9-a5d0-6925c2967bef">

## 🙆🏻‍♀️ User Service - 등록
<img width="777" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/04e38f7b-e088-4fae-8860-0c835d4eb607">

- 위 버튼을 통해 `UserServiceApplication`을 복사하여 `UserServiceApplication-2`를 생성시켜줌.
- 하지만 `UserServiceApplication-2`를 실행시켜보면 실행이 되지 않음.
  - port 번호가 중복되었기 때문!

<br>

<img width="785" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/db69f617-b4b0-421a-a398-ffc3b9b9bbbe">

- 다음과 같이 vm options를 `-Dserver.port=9002`로 설정하여 코드 내의 변경 사항 없이 실행시켜주면 됨.

<br>

<img width="900" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/15c9bacf-b37b-4a5f-af47-77f2f6db3d17">

- 유레카 대시보드를 새로고침 해보면?
  - USER-SERVICE의 Available Zones의 수가 2로 증가하였으며,
  - Status에 `localhost:9002`가 추가됨.

→ 동일한 방법으로 terminal 을 통해 실행시키는 방법도 있음.
- maven
```shell
$ mvn spring-boot:run -Dspring-boot.run.jvmArguments='-Dserver.port=9003'
```

- gradle
```shell
> ./gradlew bootrun --args ' --server.port=9003'

// java jar 기준
> java -jar "-Dserver.port=9003" ./user-service.jar

// gradle로 jar 만들기 - /build/libs에서 jar 파일 확인 가능
> ./gradlew build

// gradle로 boot 실행하기
> ./gradlew bootRun

```

## 🛣️ User Service - Load Balancer
매번 인스턴스의 포트 번호를 우리가 기입해야 한다는 점이 불편 → 이 과정을 간단히 만들어 보자!
- 0번으로 설정하면 port 충돌을 고려하지 않아도 됨.
``` yml
server:
  port: 0 # random port
```

<br>

<img width="817" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/0692d4b9-cbb0-4395-a8cb-b11d4211869b">

- 가동 후 대시 보드의 주소 위에 마우스를 올려 놓으면 다음과 같이 랜덤 생성된 포트를 확인할 수 있음.
  - 하지만 두 개의 인스턴스를 동시 실행하면 Available Zones의 수가 2로 증가하지 않았다는 것을 확인 가능.

<br>

```yml
eureka:
  instance:
    instance-id: ${spring.cloud.client.hostname}:${spring.application.instance_id:${random.value}}
```
- 다음과 같이 yml파일의 instance-id 부분을 수정하였음.

<br>

<img width="946" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/10c9361c-2126-4e78-b75d-c3cfcecf228e">

- 정상 작동 확인 완료