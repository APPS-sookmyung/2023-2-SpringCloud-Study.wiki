# Section 0. Introduction to Microservices and Spring Cloud
Written By [Lucy Oh](https://github.com/5jisoo)

## ⚒️ Software Architecture
### Antifragile
1. Auto Scaling: 자동 확장성
    - 사용자에 따라 자동으로 인스턴스 증가 가능 
2. Microservices
    - 복잡하게 얽힌 서비스
3. Chaos engineering
    - 시스템이 급격하게 예측하지 못한 상황에서도 견딜 수 있고, 신뢰성을 쌓기 위해 운영하는 소프트웨어의 실행 방법과 규칙
    - 예견되지 않은 불확실성에도 안정되게 서비스를 운영하도록 하는 방법.
4. Continuous deployments
    - CI/CD 배포 파이프라인: 지속적인 통합과 배포 파이프라인
    - 수십, 수백개의 마이크로 서비스를 빌드하고 자동화된 시스템을 구축하며 다른 작업으로 넘기는 것을 파이프라인 이라고 함. 

## ☁️ Cloud Native Architecture

### 확장 가능한 아키텍처
- 시스템의 수평적 확장에 유연
- 확장된 서버로 시스템의 부하 분산, 가용성 분산
- 시스템 또는, 서비스 애플리케이션 단위의 패키지(컨테이너 기반 패키지)
- 모니터링

### 탄력적 아키텍처
- 분리된 서비스를 cicd 파이프라인을 통해 배포하면서 시스템 적용 시간을 낮춤.
- 서비스의 종속성을 최대한 낮추고, 무상태를 유지하도록 노력해야 함.

### 장애 복구
- 특정 서비스에 오류가 발생해도 다른 서비스에 영향을 주지 않음.

## 🌨️ Cloud Native Application
### CI/CD
→ 자동으로 빌드, 테스트, 배포와 통합이 됨!
- 지속적인 통합 : CI
    - 여러 개발자로부터 **작업된 작업물을 통합**하는 형상 관리
    - 통합된 **코드를 빌드하고 테스트**하는 과정
    - ex) Jenkins, Team CI, Travis CI
- 지속적인 배포 : CD
    - **Continuous Delivery + Deployment: 지속적인 전달과 배포**
    - 실행 환경에 어떻게 배포하는지에 따라 달라짐. 
        - 수동? Continuous Delivery
        - 관리자의 계획 없이 실행 환경까지 완벽히 자동화된 배포? Continuous Deployment. 
    - **카나리** 배포 : 전체 사용자의 5퍼센트만 새 버전 서비스를 이용하게 하는 방법.
    - **블루그린** 배포 : 이전 버전과 거의 동일한 트래픽을 가진 새 버전으로 점진적으로 사용자를 이전 시키는 방법.

### Microservices
→ 한 서비스를 여러개의 서비스를 통해 나눠 구현하는 것.

### DevOps
→ 처음에 **시스템이 구현, 테스트, 배포되는 과정을 시스템이 종료될 때까지 무한반복** 함. 고객이 원하는 최선의 결과물을 산출해내는 것이 목적!
- **Development + Operation**: 개발 조직과 운영 조직의 통합.
- 고객의 요구 사항을 빠르게 반영하고, 만족도 높은 결과물을 제시하는 것에 목적을 두고 있음.
- 오류, 개선 사항은 필요할 때마다 바로 반영이 될 수 있도록(그때그때 수정될 수 있도록) 함.
    - 자주 피드백, 자주 업데이트를 거쳐 **전체 개발 일정은 조금 더뎌지더라도 지속적으로 이를 진행**하는 것을 DevOps라고 함.

### Containers
→ Microservice들을 클라우드 환경에 배포하고 서비스하기 위해 컨테이너 가상화 기술을 사용하게 됨. 
- 기존 로컬에 있던 시스템을 클라우드 시슽메에 옮기면서 탄력성 있는 시스템을 구축할 수 있게 됨.
- 기존의 하드웨어 가상화, 서버 가상화에 비해 적은 리소스를 사용하여 가상화 서비스 구축 가능.
- 특징
    - 운영체제 위에 컨테이너 가상화를 실행시키기 위한 운영체제 소프트웨어를 실행함.
    - 컨테이너 가상화에서는 공통적인 라이브러리와 리소스를 공유해서 사용하게 됨.
    - 각자 필요한 부분만 독립적인 영역에서 실행시킬 수 있음.
    - 더 적은 리소스 사용, 가볍고 빠르게 운영 가능.

## 🤔 12 Factors
[12 Factors - https://12factor.net/](https://12factor.net/)
2012년 Heroku에서 일하던 개발자들은 클라우드 시대에 적합한 애플리케이션 개발과 배포 방법에 맞는 12가지 원칙을 개념화 함. 클라우드 서비스 시에 발생했던 문제점과 개선점, 시행 착오 등을 바탕으로 만들었다고!
- [참고 자료: 클라우드 네이티브 기반 Twelve Factor 앱 개발: AWS Summit Online](https://www.youtube.com/watch?v=KmOjllGM4Fs)

- `코드 통합`, `종속성 배제`, `환경 설정의 외부 관리`, `백업 서비스의 분리`, `개발 환경과 테스트 운영 환경의 분리`, `상태 관리`, `동시성`, `서비스의 올바른 상태 유지와 개발과 운영의 통일`, `로그인의 분리`, `관리 프로세스` .. 등에 대해 다룸.

### 12 factors
1. 코드베이스
    - 각 레포에 저장된 MS의 코드 베이스를 의미함. 
    - `버전 제어`가 목적임. 
    - 형상 관리를 위해 코드를 한 곳에서 배포하고자 하는 것이 주 목적. 
    - 이후에 배포하기 위해서 코드의 통일적인 관리는 필수적이기에 굉장히 중요한 항목!
2. 종속성 배제 
    - 각 MS는 자체 종속성을 가지고 패키징되어 있기 때문에, **전체 시스템에 영향을 주지 않으면서 변경**되고, **내용 수정이 가능**하다는 뜻임.
3. 구성 정보
    - 코드 외부에서 구성 관리 도구를 통해 MS에 필요한 작업을 제어하는 것.
    - 동일한 배포가 올바른 구성이 적용된 환경에서 가능하게 만듦.
4. 서비스 지원
    - DB, Cache, Messaging Service와 같은 보조 서비스등을 이용해서 MS가 가져야 할 기능들을 추가로 지원하는 걸 얘기함.
    - 운영 프로그램 자체에서 필요한 Backing System Resource를 분리하면서 서로 code dependency를 가지지 않도록 함!
5. Build, Release, 실행 환경 분리
    - 각자 고유한 태그를 가지고 있고, 이전 상태로 돌아가는 RollBack 기능을 지원해야 하며, CI/CD 시스템을 이용하여 자동화된 시스템을 구축해야 함.
6. Process
    - 각각의 마이크로 서비스는 실행 중인 서비스와 분리된 채 자체 서비스에서 운영될 수 있어야 함. = 독립성
    - 필요한 자원은 캐시, DB등의 외부 서비스를 활용하여 데이터 동기화로 사용함.
7. Port Binding
    - 자체 포트에서 노출되는 인터페이스 및 기능과 함께 자체로 포함되어있는 기능이 있어야 함. : 다른 마이크로서비스와의 격리를 위해서!
8. 동시성
    - 많은 수의 수많은 서비스를 동일한 프로세스로 복사해서 확장해나감. 하나의 서비스가 여러가지 인스턴스에 동일한 형태로 복사가 되어 운영됨으로써 **부하 분산**을 이뤄낼 수 있음.
    - 여러 인스턴스에서 실행이 되기 때문에, 동시성을 가져야 한다는 것!
9. 인스턴스 삭제, 확장, 종료 가능성
    - 서비스의 인스턴스를 등록하고, 실행하고 삭제하는 작업을 쉽게 할 수 있어야 함.
10. 개발 단계와 프로덕션 단계를 구분
    - 운영 프로그램의 수명 주기 전반에 걸쳐서 최대한 서비스에 직접 액세스하는 기능을 방지해서 환경을 중복적이지 않고, 종속적이지 않게 서비스를 유지할 수 있도록 한다
11. 로깅 시스템 
    - 하나의 시스템 로그를 출력하는 로직은 기존의 어플리케이션 로직과 분리가 되어 어플리케이션이 실행이 되지 않는 상태라고 하더라도 로그만은 정상적으로 작동할 수 있는 상태여야 함.
    - 추가적인 모니터링 서비스를 이용하는 경우도 많음.
12. 프로세스
    - 현재 운영되고 있는 모든 마이크로서비스들을 어떤 상태로 사용되고 있으며 리소스는 어떻게 현재 쓰고 있는지에 대해서 파악하기 위한 적절한 관리도구가 있어야 함.
    - 리포팅 기술, 데이터 분석 기술이 필요.

### 12 factors + 3
1. API first
    - API를 구축함에 있어서 사용자가 어떻게 사용할 것인지 고려하여 개발해야 함을 나타냄.
2. Telemetry
    - 모든 지표는 수치화, 시각화되어 관리되어야 한다.
3. Authentication and authorization
    - API를 사용함에 있어서 **인증은 필수**가 되어야 한다.

## 🤼 Monolithic vs. Microservice
Monolith → front/back → microservice architecture
<img width="862" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/94fdc92a-ff52-4484-bb99-1d0ea8797da9">

### Monolithic 
→ 하나의 소프트웨어 안에 전부 포함시켜서 처리하는 방식 (백엔 + 프엔 등등)
- 모든 업무 로직이 하나의 애플리케이션 형태로 패키징 되어 서비스
- 데이터가 한 곳에 모여 참조되어 서비스됨.
- 문제점
    - 시스템의 일부를 수정하더라도 전체 시스템을 다시 빌드, 패키징해야 함.

### Microservice
→ 함께 작동하는 작은 규모의 서비스들! 
→ 비즈니스 기능 중심으로 구축되어야 하고, 완전하게 자동화된 배포 시스템을 사용해야 함.
- 백엔드 안에서도 각각의 서비스가 독립적으로 구분되고, 각각의 비즈니스 로직과 DB관련 로직을 정리함. (DB도 다름!)

## 🫠 Microservice Architecture란?

<img width="732" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/44685603-73f9-4240-8b28-84e54b82441e">

- 이만큼 amazon과 NETFLIX는 클라우드 서비스를 적극적으로 활용하고 있으며, 그걸 서비스 인터페이스를 통해 공개하고 있다..!

### MicroService의 특징
1. Challenges 
    - 기존의 개발 방식과 패러다임을 상당 부분 변경해야 함.
2. Small Well Chosen Deployable Units 
    - 독립적으로 가능한 형태의 작은 서비스로 이루어져야 함.
3. Bounded Context 
    - 서비스의 경계를 잘 구분해야 함.
4. RESTful 
    - 서로의 상태에 대해 REST API 방식을 사용하여 통신해야 함.
5. Configuration Management 
    - 설정 정보는 외부의 시스템에서 관리한다!: 하드 코딩 되어야 하는 정보는 바깥으로!
6. Cloud Enabled 
    - 클라우드 네이티브 기술을 최대한 활용한다
7. Dynamic Scale Up And Scale Down 
    - 부하 분산, Scale Up, Down은 동적으로 처리될 수 있어야 함.
8. CI/CD 
    - 자동 배포 관리.
9. Visibility 
    - 시각화 관리가 필요함.

## ❓ SOA vs MSA

### SOA와 MSA 비교

|             | SOA                                               | MSA                                             |
|-------------|---------------------------------------------------|---------------------------------------------------|
|  공유 지향점| 재사용을 통한 비용 절감                            | 서비스 간의 결합도를 낮추어 변화에 능동적으로 대응 |
| 기술 방식   | 공통의 서비스를 ESB에 모아 사업 측면에서 공통 서비스 형식으로 서비스 제공  | 각 독립된 서비스가 노출된 REST API를 사용 |

### REST API
RESTful Web Service
- LEVEL 0 : Expose soap web services in rest style
    - ex) `http://server/getPosts`, `http://server/deletePosts`, `http://server/doThis`
- LEVEL 1 : Expose resources with proper uri
    - 아직 http methods를 지정하고 있지는 않음.
    - ex) `http://server/accounts`, `http://server/accounts/10`
- LEVEL 2 : LEVEL 1 + HTTP Methods
    - 제공하려고 하는 리소스를 적절하게 용도와 상태에 따라서 HTTP 메소드에 맞게 설계하고, 서비스하는 단계
- LEVEL 3 : LEVEL 2 + HATEOAS
    - DATA + NEXT POSSIBLE ACTIONS 

### RESTful API를 위해 고려해야 할 추가 사항
- Consumer first: 개발자보다 소비자 입장에서 소비할 수 있는 간단한 명령어로 직관적인 API 설계 필요
- Make best user of HTTP: HTTP의 장점을 최대한 살려서 개발해야 함.
- Request Methods: 리소스 표현값에 적절한 HTTP Method가 연동되어야 함.
- Response Status: API 요청에 따른 적절한 상태 코드 전달 필요.
- No secure info in URI
- User plurals: 복수형 사용하기
- User nouns for resources: 명사형 사용하기
- For exceptions
    - define a consistent approach
    - 일관된 접근법 사용하기

## 🏢 Microservice Architecture Structures
### 가장 정석적으로 채택된 구조

<img width="90%" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/6112ab2a-4971-4d5d-b2a3-ef1532eb6fc2">

1. Client 에서 API 요청
2. API Gateway로 필요한 서비스 요청이 들어옴.
3. Service Router가 들어온 요청이 어느 Microservice로 가야 하는지 Service Discovery에서 검색하여 찾아줌.
4. Load Balancing이 직접 서비스로 이동할 수 있도록 도와줌.
- Microservice 내에서 사용하고 있는 환경 설정 정보는 외부의 Config Store를 사용.
- Microservice들은 컨테이너 가상화 기술을 통해 구성이 되어있음.
- 만들어진 어플리케이션 배포를 위해 CI/CD Automation 기술을 사용함. 외부에 있는 시스템에 배포를 하고자 할 때 사용.
- BackingServices 에는 Microservice에 저장된 다양한 storage들을 모아서 사용. 
- Messaging 처리 시스템을 통해 하나의 서비스와 다른 서비스를 연결함.
- Telemetry 기능은 모니터링 기능과 진단 기능을 가지고 있음.

### Service Mesh Capabilities
사진 상단의 Service Mesh 부분 참고
- Service Mesh? 
    - Microservice Architecture를 적용한 시스템의 내부 통신을 말함. 서비스 간의 통신을 추상화하고, 신뢰성있게 만드는 infra structure의 레이어!
    - 다음과 같은 추상화를 통해 복잡한 네트워크를 제어, 추적하고 내부 네트워크에 관련된 로직을 추가함으로서 **안정성, 신뢰성, 탄력성, 표준성, 가시성, 보안성**.. 등을 확보함.

### MSA 표준 구성요소
- CNCF : Cloud Native Computing Foundation
    - Cloud Native Interactive Landscape
    - https://landscape.cncf.io/ : Cloud Native를 구축함으로써 서로 상호 연관될 수 있는 서비스들에 대해 표시함.

## 🌿 Spring Cloud란?
- [공식 문서 - Spring Cloud](https://spring.io/projects/spring-cloud)
<img width="90%" alt="image" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/79fa877e-26f3-4f4d-8299-9707fa32328e">

```
Spring Cloud는 개발자들이 분산 시스템에서 흔히 사용되는 패턴을 신속하게 구축할 수 있도록 도구를 제공합니다. 
이 패턴에는 구성 관리, 서비스 검색, 서킷 브레이커, 지능적인 라우팅, 마이크로 프록시, 컨트롤 버스, 일회용 토큰, 전역 락, 리더 선출, 분산 세션, 클러스터 상태 등이 포함됩니다. 
분산 시스템의 조율은 보일러플레이트 패턴을 유발하며, Spring Cloud를 사용하면 개발자들은 이러한 패턴을 신속하게 구현한 서비스 및 응용 프로그램을 쉽게 구축할 수 있습니다. 
이러한 서비스와 응용 프로그램은 개발자의 개인 노트북, 베어 메탈 데이터 센터 및 Cloud Foundry와 같은 관리되는 플랫폼을 포함한 모든 분산 환경에서 잘 작동합니다.
- chat gpt..
```


## 📒 참고 자료
- [Dowon Lee - Spring Cloud로 개발하는 마이크로서비스 어플리케이션](https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C%EC%84%9C%EB%B9%84%EC%8A%A4)
- [클라우드 네이티브 기반 Twelve Factor 앱 개발: AWS Summit Online](https://www.youtube.com/watch?v=KmOjllGM4Fs)

