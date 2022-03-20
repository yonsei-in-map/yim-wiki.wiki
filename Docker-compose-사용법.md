Docker compose는 여러 docker 컨테이너로 이루어진 서비스의 관리(실행, 중단, ...)를 하나의 커맨드로 가능하도록 하는 일종의 '명령 명세서'이다.
> 주의! 현재 docker compose 는 v1, v2가 있으며 본 문서는 v2를 주로 target합니다.

### Cheat Sheet
https://engineer-mole.tistory.com/226

### [Docker compose로 빌드 및 실행](https://stackoverflow.com/questions/39988844/docker-compose-up-vs-docker-compose-up-build-vs-docker-compose-build-no-cach)
```
docker compose up
docker compose build
```

### Docker compose로 특정 service 실행
```
docker compose run SERVICENAME /bin/bash
```