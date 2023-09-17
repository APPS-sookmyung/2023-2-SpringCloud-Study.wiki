# Section 0. Introduction to Microservices and Spring Cloud
Written By [Lucy Oh](https://github.com/5jisoo)

## Software Architecture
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

## Cloud Native Architecture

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

## Cloud Native Application
### CI/CD
→ 자동으로 빌드, 테스트, 배포와 통합이 됨!
- 지속적인 통합 : CI
    - 여러 개발자로부터 작업된 작업물을 통합하는 형상 관리
    - 통합된 코드를 빌드하고 테스트하는 과정
    - ex) Jenkins, Team CI, Travis CI
- 지속적인 배포 : CD
    - Continuous Delivery + Deployment: 지속적인 전달과 배포
    - 실행 환경에 어떻게 배포하는지에 따라 달라짐. 
        - 수동? Continuous Delivery
        - 관리자의 계획 없이 실행 환경까지 완벽히 자동화된 배포? Continuous Deployment. 
    - 카나리 배포 : 전체 사용자의 5퍼센트만 새 버전 서비스를 이용하게 하는 방법.
    - 블루그린 배포 : 이전 버전과 거의 동일한 트래픽을 가진 새 버전으로 점진적으로 사용자를 이전 시키는 방법.

### Microservices

### DevOps
→ 처음에 시스템이 구현, 테스트, 배포되는 과정을 시스템이 종료될 때까지 무한반복 함. 고객이 원하는 최선의 결과물을 산출해내는 것이 목적!

### Containers
→ Microservice들을 클라우드 환경에 배포하고 서비스하기 위해 컨테이너 가상화 기술을 사용하게 됨. 



