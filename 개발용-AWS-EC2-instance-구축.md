AWS 에서 개인적으로 개발용 EC2 인스턴스 구축하는 방법을 공유 드립니다.

## AWS 접속
1. https://aws.amazon.com/ko/ 에서 계정을 생성하고 로그인
1. 대시보드에 접속, 우 상단에 region(ap-northeast-2 추천) 선택

## EC2 인스턴스 만들기
1. 대시보드에서 인스턴스 시작 버튼 클릭
1. 원하는 이미지 선택 (예 : Ubuntu Server 20.04)
1. 원하는 인스턴스 유형 선택 (예 : t2.micro for freetier usage), 검토 및 시작 버튼 클릭
1. 인스턴스 접속 보안 설정
   - 키 페어를 생성할 경우, 키 페어 유형 RSA 선택 및 이름 입력 후 다운로드
   - 해당 키 페어는 인스턴스 접속을 위한 비밀번호와 같은 파일이므로 보관 잘 보관 해야 함
   - 키 페어를 선택/생성하지 않을 경우 비밀번호를 통한 접속을 해야함. 편리하지만 보안에 취약한 방식.
     - 이 경우 로컬 터미널에서 ssh 접속이 불가능함. AWS 대시보드에서 해당 인스턴스를 찾은 뒤 인스턴스에 연결 -> EC2 인스턴스 연결 -> 연결 버튼을 눌러 최초로 접속한 후에 비밀번호 설정을 해야함.

## 우분투 초기 세팅
### SSH 비밀번호 접근 설정
[How to enable password auth in aws ec2 instances](https://rakeshwrites.medium.com/how-to-enable-password-authentication-in-aws-ec2-instances-26fbdddd74b0#:~:text=Step%201%3A%20Log%20in%20to,choice%20using%20the%20private%20key.&text=Step%202%3A%20Setup%20a%20password,command%20along%20with%20the%20username.&text=Step%203%3A%20Open%20the%20sshd_config%20file.)와 같은 방법으로 비밀번호 접근 설정 가능.
### 패키지 업그레이드
```shell
sudo apt update -y
sudo apt upgrade -y
```
### 필수 패키지 설치
```shell
sudo apt install curl
```
### Docker 설치
[Linux machine에 docker 설치](https://github.com/yonsei-in-map/yim-wiki/wiki/Docker-%EC%82%AC%EC%9A%A9%EB%B2%95#linux-machine-%EC%97%90-docker-%EC%84%A4%EC%B9%98)