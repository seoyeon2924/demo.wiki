2020.06.15
MSA 수업 

http://msaschool.io/
http://msaez.io/ 
----------------------
httpie 설치 : 파이썬 먼저 깔고 pip로 설치 

-------------------------
Rest API 에서 
- Put 은 전체 리소스 교체 
- Patch는 부분 교체 

---------------------------
REST Client 도구 - Httpie
-----------------------

** ALT + Insert : Getter Setter 
Rest Repository => hateoas?? 
hateos가 기본적인 정보를 같이 출력해줌 

=> Aggregate를 만들어줌 ?

@PostPersist , PrePersist, PostUpdate,Preupdate, Postremove,Preremove 중에 
언제 event를 발행할지 결정 
=> 이벤트를 발행하면서 message 큐에 이벤트 발행되었다는 정보를 입력, 
메세지 큐에 넣는함수 받아오는함수 나눠져있음 

kafka를 위한 스프링 라이브러를 pom.xml에 추가해야됨 
https://blusky10.tistory.com/366 // 카프가 설치 

스크립트 입력하기 
kafka-server-start.bat ../../config/server.properties

kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic shop

kafka-topics.bat --list --zookeeper localhost:2181
kafka-console-producer.bat --broker-list localhost:9092 --topic skcc
kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic skcc --from-beginning

kafka-console-consumer --bootstrap-server localhost:9092 --topic shop --from-beginning

kafka-console-consumer --bootstrap-server localhost:9092 --topic shop2 --from-beginning