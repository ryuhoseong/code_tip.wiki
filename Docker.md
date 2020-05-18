Docker 를 이용한 Jekins 설치
==============
**1. 설치**

**1-1. offline 설치**

**2. 명령어**

**3. 이슈**

**4. sw**
- - -

1.1 docker pull jenkins/jenkins

1.2 image 확인 명령어
* docker images

1.3 docker run -u root -p 8080:8080 -p 50000:50000 jenkins/jenkins

1.4 실행여부
* docker ps
* docker ps -a

1.5 http://localhost:8080

1.6 container 접속
* docker exec -it [container id] bash

1.7 jenkins 접속
* localhost:18080

1.8 password 확인
* cat /var/jenkins_home/secrets/initialAdminPassword

1-1.1 download
* https://download.docker.com/linux/static/stable

1-1.2 압축해제
* tar xvfz

1-1.3 이동
* cp docker/* /usr/bin

1-1.4 실행
* dockerd


2.1 container 종료
* docker stop [container_name]

2.2 container 삭제
* docker rm [container_name]

2.3 container 실행
* docker start [container_name]

2.4 docker image 삭제
* docker rmi [container_name]

2.5 vi 설치
* apt-get update
* apt-get install vim

2.6 container 나오기
* exit

2.7 정지된 모든 iamges 삭제
* docker rm $(docker ps -a -q)

2.8 docker export images
* docker save [OPTIONS] IMAGE [IMAGE...]
* ex) docker save -o jenkins jenkins/jenkins

2.9 docker import images
* docker load [OPTIONS]
* ex) docker load -i jenkins/jenkins

3.1 보안정책으로 offline 모드일때
* /var/jenkins_home/hudson.model.UpdateCenter.xml http 로 변경
* docker container 재시작해야 반영

4.1 kitematic
* https://github.com/docker/kitematic/releases
