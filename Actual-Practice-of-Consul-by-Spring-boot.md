> https://www.youtube.com/watch?v=K3CUVNEYWf8&t=487s // consul 초보들을 도와주시는 surana 선생님

이분 유튜브를 통해 커맨드 라인에서의 실습을 해봤다. 영어 발음이 좋으셔서 듣기 편한편. 나는 골수 윈도우 유저라 커맨드 환경을 아직도 너무 어색해하고 있지만 맥북을 쓰고나서부터는 그래도 금방 적응하고 있는것 같아서 다행이다.

### 우선 Json 파일을 만들어 service를 만들어주거나 커맨드에서 외부 서비스를 등록해보았다.

`/etc/consul.d` 폴더를 config 폴더로 등록했었기에 여기에 demoServer.json 등을 만들어두면 agent 시작시 자동으로 등록되게 할 수 있다.

agent 시작 후 외부 서비스를 등록하는 법은 다음과 같다.

- json 파일을 curl로 요청해서 service로 등록하는 방법 : curl -X POST -H "Content-Type: application/json" -d @FILENAME DESTINATION 요청보낼주소

- 외부 서비스를 curl로 요청해서 service로 등록하는 방법 : curl -X PUT -d '{"Datacenter":"dc1", "Node":"naver", "Address":"www.naver.com", "Service":{"Service":"shop", "Port":80}}' 요청보낼주소


---

