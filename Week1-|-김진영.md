# Section 1. Microservice와 Spring Cloud 소개 

## Software Architecture
* 1960~1980: fragile, cowboys
* 1990~2000s: robust, ditributed
* 2010s~: resilient/anti-fragile, cloud native 

* Antifragile
    * auto scaling: 자동확장성을 가짐 (사용량에 따라 인스턴스 개수를 늘릴 수 있음) 
         * ex) 쇼핑몰 비수기에 인스턴스 수를 줄인다던가 등 
    * microservices: 복잡하게 얽혀져 있는 서비스들 (ex. netflix) 세분화되어있음.
    * chaos engineering: 시스템이 급격하게 예기치 못한 상태에도 견딜 수 있음. 예견되지 않은 불확실성에도 안정적으로 서비스할 수 있도록 함 
    * continuous deployments: CI/CD

## Cloud Native Architecture
* 확장 가능한 아키텍처
   * 시스템의 수평적 확장에 유연
   * 확장된 서버로 시스템의 부하 분산, 가용성 보장
   * 시스템 또는, 서비스 애플리케이션 단위의 패키지 (컨테이너 기반) 
   * 모니터링 
* 탄력적 아키텍처
   * 서비스 생성-통합-배포, 비즈니스 환경 변화에 대응시간 단축
   * 분할된 서비스 구조 
   * 무상태 통신 프로토콜 
   * 서비스의 추가와 삭제 자동으로 감지
   * 변경된 서비스 요청에 따라 사용자 요청 처리 (동적 처리)
* 장애 격리 (fault isolation)
   * 특정 서비스에 오류가 발생해도 다른 서비스에 영향 주지 않음 
   * 장애 복구에 뛰어남 

## cloud native application
* cloud native architecture에 의해 설계/구현된 애플리케이션
* microservices로 개발
* CI/CD: 시스템에 의해 자동 통합, 빌드, 테스트, 배포
* DevOps: 시스템이 종료될때까지 무한 반복하여 최선의 결과물을 생성
1. CI/CD 
    1. CI: 지속적인 통합(Continuous Integration) 
        * 결과물을 통합하기 위한 형상 관리 / 통합된 코드 관리 및 테스트 
    2. CD: Continuous Delivery/ Continuos Deployment
        * pipe line 
2. DevOps: Development+Operations 
    * 고객의 요구사항을 빠르게 반영 -> 만족도 높은 결과물 제시 
    * 전체 개발 일정이 완료될때까지 지속적으로 진행 
3. Container 가상화
    * cloud native architecture의 핵심 
    * 적은 리소스를 사용하여 가상화를 구축 

## 12 Factors
* Cloud native application 개발 및 운영 시 고려해야할 항목 12가지 
1. Base Code -> 코드를 한 곳에서 배포하는 것 
2. Dependency Isoluation -> 자체 종속성
3. Configurations -> Microservice에 필요한 작업 제어
4. Linkable Backing Services -> 보조 서비스 이용 
5. Stages Of Creation -> Build, Release, Run 분리 
6. Statelees Processes -> 자체 프로세스에서 운영되어야함
7. Port Binding -> 자체 포트에서 노출되는 인터페이스 및 자체 포함 기능 있어야함
8. Concurrency -> 동일한 프로세스 복사(확장)
9. Disposability -> 인스턴스 자체의 기능
10. Development & Production Parity -> 수명 주기 전반에 걸쳐 환경 자체를 중복되지 않고, 종속적이지 않아야함
11. Logs -> Microserveice에 의해 생성된 로그를 이벤트 스트림으로 처리 -> Application이 실행되지 않는 상태라고 하더라도 로그가 작동되어야 함
12. Admin Processes For Eventual Processes -> 리소스 사용을 파악할 수 있는 적절한 도구가 있어야 한다 -> 데이터 정리 및 데이터 분석 도구
* 최근에는 +3 

## monolithic vs msa
* 차이점: 하나의 서비스를 구성하고 있는 크기 
* Monolith: 필요한 모든 요소를 하나의 소프트웨어 안에서 처리 
* Front&Back: Monolith와 Microservice architecture의 중간방식 
* Microservics: 각각의 구성 요소 및 서비스 분리 

## microservice architecture
* 서비스 간 종속성 최소화, 응집력 높일 수 있게 하는 것 

## soa vs msa 
* SOA: 서비스 지향 아키텍처 
* 차이점: 서비스 공유 지향점은 같지만 서비스 공유 크기에 차이 존재 

## Spring cloud
* load balancing: 부하분산, 2~3 이상의 중앙처리장치(저장장치) 컴퓨터 자원들에게 작업을 나눔 

## 후기 
* 강의 들을 시간이 부족해서(이번주 일정이 좀 빠듯했어요) 흘러듣듯이 들었는데 뭔소린지 몰라서 급한 일정 끝나고 다시 한번 봐야할 것 같습니다.. 

