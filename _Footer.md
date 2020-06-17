도구기반 CNA구현
MSAEZ : msaez.io가 이벤트 스토밍하면 코드도 알아서 만들어줌 

*참고영상 : https://youtu.be/C1B5O6CM9zs

**이벤트 스토밍
Policy는 다른팀에서 붙이는 거임 
Bounded Context를 나눈다음에 Context Mapping (Policy붙인 데에서 가져가기, 관계를 잡아주기)

*Pub/Sub : Policy를 연결하면 카프카를 타는 비동기 
*Req/Res : Command를 연결하면 동기식

사실 Pub/sub관계로 연결되는 게 제일 좋음! (동기화가 되야 되는거는 애초에 Micro service로 쪼개지 않는게 제일 좋음)

이벤트가 발행되는 시점 
trigger time 6개, get은 도메인 변화 x 

msaez에서 프로젝트 이름이 카프카  topic이 됨 
로컬네임이 java의 package name으로 들어가게 되고 

Gateway까지 만들어줌 ! 개쩜 ! 

***AWS 로그인
https://kcloud-academy.signin.aws.amazon.com/console
admin12
skcc1234!

*access key user12 잘못만듬 ㅋㅋ 
AKIAQYU2ROSKZJTU2IGI
NF9m14PP05HqzYIoY30tfpIfnzBj5Nsokjtza6iw
ap-southeast-1 // region코드 

user11 
AKIAQYU2ROSKQR25J7L7
JI1HalEpMVXWl/m296RR13Xm2+j+GVD0Qb8+0Dfz
ap-northeast-1

** 9092(카프카) 리스닝 하고 있는지 Check!
netstat -lntp

** 프로젝트 포크 떠와써, Edit, Code에서 Cloud IDE 환경으로 접속 (VSCODE)
-> GIT, AWS, 쿠퍼네티스 



1. aws configure 잡기 

2. AWS 클러스터 생성 
eksctl create cluster --name admin11-cluster --version 1.15 --nodegroup-name standard-workers --node-type t3.medium --nodes 1 --nodes-min 1 --nodes-max 3

3. AWS 클러스터 토큰 가져오기
aws eks --region ap-northeast-1 update-kubeconfig --name admin11-cluster

//카프카
토픽만들기 (토픽은 주키퍼가 만들지롱)
/usr/local/kafka/bin/kafka-topics.sh --zookeeper localhost:2181 --topic eventTopic --create --partitions 1 --replication-factor 1

이벤트 발행하기 
/usr/local/kafka/bin/kafka-console-producer.sh --broker-list localhost:9092 --topic

이벤트 리스닝하기 
/usr/local/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic eventTopic --from-beginning



/usr/local/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic shopide --from-beginning

** 카프카 통신 원리 
이벤트는 기본적으로 AbstractEvent 를 상속받기 때문에 kafka channel 에 넣읗때, 이벤트 타입에 class 이름 time stamp를 넣어줌 

---------------------------------------------------------------------

이미지로 만들어서 dochub에 올리기 
**독 파일 이있는곳에서!

1. mvn package -Dmaven.test.skip=true
2. cp target/*SNAPSHOT.jar app.jar
3. docker build -t seoyeon2924/admin11-order:v1 .
4. docker push seoyeon2924/admin11-order:v1


ECR에 올리기 
1. ECR 레포지토리 생성에 가서 레포지토리이름 가져오기 
052937454741.dkr.ecr.ap-northeast-1.amazonaws.com/amdin11-order:v1

2. build
docker build -t 052937454741.dkr.ecr.ap-northeast-1.amazonaws.com/amdin11-order:v1 .

3. 토큰 생성 ( 도커클라이언트가 ECR에 접근할 수 있도록 , 토큰을 생성하는 것)
aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin 052937454741.dkr.ecr.ap-northeast-1.amazonaws.com
오류발생 시 아래 명령어로 대체 
docker login --username AWS -p $(aws ecr get-login-password --region ap-northeast-1) 052937454741.dkr.ecr.ap-northeast-1.amazonaws.com


//평가 설명
** 평가관련
- java와 관련된 생활코딩 youtube 보기 
- spring jpa 보기 
- rest api 보기 


팀평가 
팀평가 시나리오 필요 => 유사하면 안되고 적어도 3개 4개? 
분석설계 : 핵사고날아키텍처, 이벤트 스토밍 40% 
구현운영 : CNA 30%, aws에 올리기 30%
팀평가는 2일간 팀주제를 뭐로 할지 정하기 

개인평가 


전사 TCL : Level2 하면 TCL등록할 수있음 
이번주까지 시나리오 제출하고 그 주제로 등록해도됨 
5개월동안 활동할 수 있고 100만원 쓸 수 있음 => cloud 실습 
결과보고서 
교육시간 한달에 32시간 
오픈테크 .. ? 뭐라고 
learning portal에 들어가면 