Docker 를 이용한 Jekins 설치
==============
**1. 설치**

**2. Issue**
- - -

1.1 docker pull jenkins

1.2 docker images
* image 확인 명령어

1.3 docker run -d -p 8080:8080 -p 50000:50000 -v /jenkins:/var/jenkins_home --name jenkins -u root jenkins/jenkins

1.4 docker ps
* 실행여부
* docker ps -a

1.5 container 종료
* docker stop [container_id]

1.6 container 삭제
* docker rm [container_id]
