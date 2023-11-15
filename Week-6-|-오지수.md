# Section 5. Catalogs and Orders Microservice
Written By [Lucy Oh](https://github.com/5jisoo)

## ☁️ User Microservice - 사용자 조회

### User Service와 API Gateway가 연결되지 않는 이유

> Users Service의 URI와 API Gateway의 URI가 다르기 때문.

실제로 Client가 요청할 때는 `http://IP:8000/user-service/health_check`로 요청을 함.

`user-service`라는 접두사가 붙었기에 정상적으로 user service라는 micro service로 요청이 전달이 되었으나, <br>
해당 url은 `/health_check` 가 아닌, `/user-service/health-check` 로 전달되는 것!

## ☁️ User Microserivce와 Spring Cloud Gateway 연동

## ☁️ Catalogs Microservice