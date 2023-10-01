# Section 2. API Gateway Service
Written By [Lucy Oh](https://github.com/5jisoo)
## 🚪 API Gateway란?
### API Gateway의 구조
- API Gateway: 사용자가 설정한 라우팅 설정에 따라서 각각 엔드포인트로 클라이언트를 대신해서 요청하고 응답을 받으면 다시 클라이언트한테 전달해주는 프락시 역할을 함.
  - 시스템의 내부 구조는 숨기고 외부의 요청에 대해서 적절한 형태로 가공해서 응답 가능.

<img width="900" src="https://github.com/APPS-sookmyung/2023-2-SpringCloud-Study/assets/96935231/be89685d-6cfb-4265-9a81-cf20a9ad57cf"/>

위와 같이 API Gateway가 각각의 마이크로 서비스로 요청되는 모든 정보에 대해서 일괄적으로 처리 해줌. 
- 인증 및 권한 부여
- 서비스 검색 통합
- 응답 캐싱
- 정책, 회로 차단기 및 QoS 다시 시도
- 속도 제한
- 부하 분산
- 로깅, 추적, 상관 관계
- 헤더, 쿼리 문자열 및 청구 변환
- IP 허용 목록에 추가

<br> 

### Netflix Ribbon


## 📹 Netflix Zuul - 프로젝트 생성


## 🌿 Netflix Zuul - Filter 적용


## ☁️ Spring Cloud Gateway 란?


## 🖥️ Spring Cloud Gateway - 프로젝트 생성


## 🪴 Spring Cloud Gateway - Filter 적용