
***
> Consul을 통해 서비스를 레지스트리에 등록하고 헬스 체킹을 해본 다음 서비스 취소해보기!


<h1>Consul 설치</h1>

https://www.consul.io/downloads.html에 접속한다.

OS별로 나눠서 다운받을 수 있고 다운로드 받은 파일을 실행시켜주면 알아서 설치해준다.

![](Service-Discovery-Practice/consul1.png)

./consul agent -dev -config-dir="/etc/consul.d" &


consul을 실습해보기전에 consul architecture를 이루고있는 역할들에 대해 구체적으로 정리할 필요가 있다.

