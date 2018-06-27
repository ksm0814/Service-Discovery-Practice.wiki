
***
> Consul을 설치하고 직접 서비스 등록해보기!


<h1>Consul 설치</h1>

https://www.consul.io/downloads.html에 접속한다.

OS별로 나눠서 다운받을 수 있고 다운로드 받은 파일을 실행시켜주면 알아서 설치해준다.

![](https://github.com/ksm0814/Service-Discovery-Practice/blob/master/consul1.png)

잘 실행되는지 확인하려면 `consul -v` 를 쳐서 버전을 확인해보자.

만약 그런 command가 없다는식으로 나오면 profile이나 bash 파일에 PATH를 잘 등록하지 못한것이다.

<h1>Consul에서 agent 실행</h1>

> https://www.consul.io/docs/internals/architecture.html 아키텍처에 대한 친절한? 설명을 해준 홈페이지

consul은 agent라는게 반드시 실행되어야 한다. 그리고 이 agent는 클러스터의 일부가 되는 모든 노드들에서 반드시 돌아가야 한다고 한다.

consul agent를 실행하기 위해 몇가지 설정을 해주자!

## 1. 데이터와 설정파일이 들어갈 폴더를 만들어준다.

`
sudo mkdir -p /data/consul`

`sudo mkdir -p /data/consul-ui`

`sudo mkdir -p /etc/consul.d/server`

`sudo chown -R 계정:계정 /data/consul /data/consul-ui /etc/consul.d
`

'계정'에 권한을 부여할 계정을 입력해주면 된다.

.d로 네이밍 된것은 설정파일을 위한 저장소라고 생각하면 된다.

## 2. 암호화를 위한 키를 생성해줘야 한다.

`consul keygen`

나온 키값을 복사해둔다.

## 3. /etc/consul.d/server에다가 config 파일을 만들어준다

`vim /etc/consul.d/server/config.json`

내용은

`{
  "bootstrap": true,
  "server": true,
  "datacenter": "test",
  "ui_dir": "/data/consul-ui",
  "data_dir": "/data/consul",
  "encrypt": "keygen을 통해서 생성한 키값",
  "addresses": {
      "http": "consul 서버 ip"
  }
}`

이제 agent를 실행할 준비가 다 됐다.

## 4. Consul agent 실행

`consul agent -dev -config-dir="/etc/consul.d" &`

이렇게 하면 consul agent가 시작되면서 꽤 많은 로그들을 보여준다. 

뒤에 & 표시는 안붙여도 상관없지만 백그라운드 프로세스로 돌아가게 하려면 붙여주는게 편하다.

> http://서버ip:8500/ui consul에서 지원하는 ui형 모니터링으로 service탭에 consul이 들어가있는걸 볼 수 있다.

여기까지 잘 됐다면 성공!

---
<h1>Consul에서 서비스 등록하기<h1>

서비스를 등록하기 위해 서버를 띄울건데 내가 띄울 서버는 nodejs로 만든 아주아주 간단한 hello world 서비스다. 그냥 켜면 hello world만 출력될뿐인 목적상실 서버다.

사실 이번 서비스 등록을 위해 nodejs를 처음 써봤는데 설치도 쉽고 가벼운 서버라는 인상이 처음부터 강하다!

`{"service": {"name": "HelloServer", "tags" : ["test"], "port": 3000}} `

아까 만들어줬던 consul.d 폴더를 기억하는가? 그 설정 폴더 안에 위와 같은 내용의 demoServer.json을 저장했다.

이제 다시 agent를 시작해보면 여러가지 로그가 뜨는데 그중에

> Synced service "HelloServer"

이런식의 로그가 보이면 성공이다!

![](https://github.com/ksm0814/Service-Discovery-Practice/blob/master/consul2.png)
Ui의 서비스 탭에 가도 같은 내용을 볼 수 있다. 

---
### NEXT STEP

1. 레지스트리에 서비스 등록을 해봤으면 취소도 당연히 해야한다!

2. 서비스의 헬스체킹을 어떻게 하고 consul 내부가 어떻게 이루어져있는지 더 자세히 본다.