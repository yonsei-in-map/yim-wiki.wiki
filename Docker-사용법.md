Docker란 [리눅스 컨테이너를 기반으로 하여 특정한 서비스를 패키징하고 배포하는데 유용한 오픈소스 프로그램](https://velog.io/@ckstn0777/%EB%8F%84%EC%BB%A4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80)이다.

## Docker 설치
### 리눅스

**스크립트를 이용한 설치 [[참고](https://dongle94.github.io/docker/docker-ubuntu-install/#%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-%EB%B0%8F-http-%ED%8C%A8%ED%82%A4%EC%A7%80-%EC%84%A4%EC%B9%98)]**
```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

**도커 버전 확인**
```shell
sudo docker version
```

**컨테이너 실행**
```shell
sudo docker run --rm hello-world
```

**Sudo 권한 없이 docker 실행 [[참고](https://dongle94.github.io/docker/docker-permission-error/)]**

Docker는 머신 내부에서 unix socket 통신을 기반으로 작동한다. 소켓 파일은 보통 `root` 사용자의 소유로 설정되어있기 때문에 `docker` 명령어를 실행하기 위해선 `sudo`권한이 필요하다. 매번 docker를 작동하기 위해 `sudo`명령어를 입력하는 것은 귀찮은데, 일반 사용자에게 `docker` 명령어와 관련된 소켓의 접근 권한을 부여하는 작업을 통해 이를 해결할 수 있다.

터미널에 다음과 같이 입력하여 현재 사용자의 속해있는 그룹을 확인한다. `docker`가 출력에 있는지 확인한다.
```shell
groups $계정명
```

없다면
```shell
sudo groupadd docker
sudo usermod -aG docker $계정명
```
이후 터미널 세션을 재접속한다.

### 윈도우
WSL2와 [Docker for Windows](https://docs.docker.com/desktop/windows/install/)를 이용하면 리눅스 인스턴스 없이도 도커 환경을 사용할 수 있다.


## Docker 컨테이너 실행

### [이미지 받기](https://docs.docker.com/engine/reference/commandline/pull/)
```shell
docker pull [OPTIONS] NAME[:TAG|@DIGEST]
```

### [이미지로 컨테이너 실행](https://docs.docker.com/engine/reference/commandline/run/)
```shell
docker run -d -t -p <HOSTPORT>:<CONTAINERPORT> --name <CONTAINERNAME> IMAGENAME
docker run -p 80:80 --name container_yim --privileged --v im-webserver/app:/workspace :/workspace/node_modules yim-webserver:nest
```

## Docker 이미지 생성
[[참고](https://ryu-e.tistory.com/10)]

### DockerFile
```shell
docker build -t IMAGENAME[:TAG] .
```

### Commit
-

### Github Container Registry에 푸쉬하기
```shell
cat .\ghcr | docker login https://ghcr.io -u %id% --password-stdin
docker tag yim-webserver:nest ghcr.io/%repo%/%image%:%tag%
docker push ghcr.io/%repo%/%image%:%tag%
```

## Docker & Node.js
https://ui.toast.com/weekly-pick/ko_20160823

### Docker에서 dependency module 한 개만 후딱 추가하고 싶으면?
```
docker run --rm
npm install ~~
```

## Trouble Shooting
- Windows 에서 EPERM등의 permission issue가 있는 경우
  - `docker run`에 `--privileged` 옵션 넣기

- 특히 npm 설치시 해당 이슈가 생기면
  - ```
    npm config set unsafe-perm true
    npm install --no-bin-links
    ```
- `node-modules`등 라이브러리 폴더의 volume mount를 제외하고 싶은 경우
  - container의 제외하고 싶은 폴더와 host의 null 폴더를 mount하면 됨. (= 아무 폴더도 mount하지 않으면 됨)