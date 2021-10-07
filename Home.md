# Service Discovery 


## What is Service Discovery
    * 서비스의 네트워크 위치 정보를 관리

MSA - 마이크로 서비스 아키텍처(이하 MSA)적용으로 하나의 큰 서비스가 기능/비지니스 단위의 작은 서비스로 분할.
REST - 각 서비스는 다른 서비스의 ip/port정보를 기반으로 통신이 가능하며 이런 네트워크 위치 정보는 cloud 서비스에서는 동적으로 할당됨. (auto-scaling, containers)
![Richardson-microservices-part4-1_difficult-service-discovery](https://user-images.githubusercontent.com/10290036/136360396-f3d35acd-c4ce-4095-acdd-ecb15293d68c.png)

이런 네트워크 위치 정보 및 상태를 관리하는 기능을 Service Discovery라고 함.


## Client-side Discovery vs Server-side Discovery
###  Client-side Discovery
Service Client가 직접 target 서비스를 찾고 로드벨런싱 해야함.
1. 각 서비스들은 시작시 자신의 네트워크 정보를 Service Registry에 등록
2. 각 서비스들은 종료 시점에 Service Registry에서 삭제됨
3. Service Registry는 등록된 서비스의 상태를 지속적으로 모니터링함.
![Richardson-microservices-part4-2_client-side-pattern](https://user-images.githubusercontent.com/10290036/136360385-eafbb636-39b5-484c-ac60-bd43453e8ea6.png)

ex> Netflix Eureka, Netflix Ribbon



###  Server-side Discovery
Service Client 앞에 Proxy서버(로드벨런서)를 두고 서버가 서비스를 관리함.
![Richardson-microservices-part4-3_server-side-pattern](https://user-images.githubusercontent.com/10290036/136360404-3135a386-2f14-4ac7-bbfa-d35b22e0360a.png)

ex> AWS ELB



## Service Registry
각 서비스의 네트워크 위치 정보를 저장하는 데이터베이스
ex> zookeeper, consul, etcd, eureka





