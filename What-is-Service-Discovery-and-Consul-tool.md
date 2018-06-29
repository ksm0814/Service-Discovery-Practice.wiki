<h1>Service Discovery</h1>
서비스 디스커버리는 registeration 해놓은 정보들을 찾을수 있게 해주는 프로세스 
= 어떤 서비스가 어떤 정보를 가지고 동작하는가에 대해 실시간으로 반영해준다.

Discovery pattern은 두가지, 하지만 기본적으로 서비스 레지스트리를 통해 서비스 등록/취소 등을 해준다. 


client-side 패턴은 클라이언트가 로드 밸런싱 알고리즘을 가지고 가능한 서비스 인스턴스에게 요청을 보내는 형식이다.

![client-side-pattern](https://cdn-1.wp.nginx.com/wp-content/uploads/2016/04/Richardson-microservices-part4-2_client-side-pattern.png)

server-side 패턴은 클라이언트가 로드 밸런서를 통해 서비스에게 요청을 보내면 로드밸런서가 서비스 레지스트리에게 쿼리해서 각 요청을 사용 가능한 서비스로 라우팅해준다. 

![server-side-pattern](https://cdn-1.wp.nginx.com/wp-content/uploads/2016/04/Richardson-microservices-part4-3_server-side-pattern.png)


서비스 디스커버리의 핵심은 Service Registry. 서비스 인스턴스의 네트워크를 위치를 포함하는 데이터베이스다. 서비스 디스커버리가 나오게 된 계기가 동적인 주소 할당때문이기에 레지스트리는 가용성이 매우 높고 항상 already-update 상태를 유지해야한다.

클라이언트는 서비스 레지스트리에서 얻은 네트워크 위치를 캐싱 가능하지만 그 정보는 언제든 옛날 정보다 될 수 있기에 클라이언트에서 서비스를 못찾을 수 있다 --> 일관성을 유지하기 위해 복제 프로토콜을 사용하는 서버 클러스터로 구성된다.

---
<h1>Consul</h1>

서비스 레지스트리는 etcd, consul , ZooKeeper 등이 있다.
 
유레카는 다른 서버에 클라이언트를 복사할때 보장을 못해준다고 한다. consuldms Raft protocol을 사용하기에 강력한 일관성을 보장한다.
etcd는 고가용성, 강력한 일관성에 분산형 키밸류 저장소를 저장하지만 디스커버리 시스템을 따로 구축해야 한다고 한다.
그리고 헬스 체킹에 대한 지원이 consul이 더 폭넓다. 여러 데이터 센터에 대한 기본 지원이 더 좋다 하는데 그건 아직 잘 모르겠다.



![consul](https://technologyconversations.files.wordpress.com/2015/09/consul-registrator-consul-template2.png)

키밸류 저장소일 때 이러한 시스템들이 비슷한 의미를 가지나 consul을 사용할 때는 더 고급 사례에 차이가 분명해진다.

<b>etcd와는 달리 서비스 디스커버리 시스템을 구현하므로 직접 구축하거나 제 3자를 사용할 필요가 없다. 노드위에 실행되는 서비스의 헬스 체킹도 포함된다. consul은 서비스 디스커버리를 위한 기본 도구를 제공하기 때문에 다른 도구들 처럼 수작업 솔루션과 타사 솔루션을 필요로 하지않는다.</b>


*참고자료*
https://technologyconversations.com/2015/09/08/service-discovery-zookeeper-vs-etcd-vs-consul/ (서비스 디스커버리 : 툴들 비교)

https://www.nginx.com/blog/service-discovery-in-a-microservices-architecture/ (마이크로서비스 아키텍처 안의 서비스 디스커버리)

https://sreeninet.wordpress.com/2016/04/17/service-discovery-with-consul/ (consul example)

https://www.consul.io/intro/index.html