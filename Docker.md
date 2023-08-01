실행중인 컨테이너 확인
* docker ps

container에 접근 명령어
* docker exec -it [container name] bash
```
$ docker exec <container name> <command>
 
ex) docker exec snowdeer_docker echo "Hello, SnowDeer"
```
 
container ip확인
* docker inspect container_id/container name

윈도우의 docker에서 url 확인
* docker-machine ls

컨테이너를 시작하거나 재시작, 정지하는 명령어
```
$ docker start <container name>        
$ docker restart <container name>      --재시작
$ docker stop <container name>          --정지
```

현재 실행중인 컨테이너 접속
```
$ docker attach <container name>
```
컨테이너 삭제
```
$ docker rm <container name or id>
```

컨데이너 모두 삭제(remove all stopped containers)
```
$ docker rm $(docker ps -a -q)
```

docker로 hbase 설치

docker search hbase  : hbase 검색

* docker pull harisekhon/hbase:1.3
```
docker run -d -h myhbase -p 2181:2181 -p 8080:8080 -p 8085:8085 -p 9090:9090 -p 9095:9095
-p 16000:16000 -p 16010:16010 -p 16201:16201 -p 16301:16301 --name hbase1.3 harisekhon/hbase:1.3
```
* -p : port를 매핑
* -h : container host name
* --name: container 이름을 지정

 
 
Hbase note
Shell 진입
$ hbase shell
 
테이블 리스트 확인
> list 
테이블에 저장된 데이터 확인
> scan '테이블명'
 
table1 테이블을 삭제하기 위해 disable과 drop을 실행한다.
 
> disable 'table1'
0 row(s) in 1.1150 seconds
 
> drop 'table1'
0 row(s) in 1.0580 seconds
 
> list 'table1'
TABLE
0 row(s) in 0.0230 seconds

### Docker Compose
Docker Compose는 multi-container Docker 애플리케이션을 정의하고 실행하기 위한 도구다. 많은 양의 명령어를 입력하는 대신 yaml 파일을 통해 컨테이너를 쉽게 생성할 수 있고 커맨드 라인 도구로 시작, 정지, 재부팅, 삭제 등의 작업을 포함하여 multi-container를 관리할 수 있다.

#### 명령어를 통한 Redis 설치
* 하위 명령어로 Redis 이미지 검색
`$ docker search redis`
* 이미지 다운
`docker pull redis:x.x.x`
* container 실행
```
docker run -d -name m—redis -p 6379:6379 --network m-network --privileged=true -v /opt/docker/redis/conf/redis.conf:/etc/redis/redis.conf -v /opt/docker/redis/data:/data redis:6.0.3 redis-server /etc/redis/redis.conf
```
* -d : 백그라운드 실행
* -p : port를 매핑
* -h : container host name
* —-network : 네트워크 지정, 동일한 네트워크 지정하면 컨테이너 간 네트워크 가능하다
* --name: container 이름을 지정
* —-privileged: true면 컨테이너의 root사용자에게 root 권한을 부여
