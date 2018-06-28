> https://www.youtube.com/watch?v=K3CUVNEYWf8&t=487s // consul 초보들을 도와주시는 surana 선생님



-json 파일을 curl로 요청해서 service로 등록하는 방법 : curl -X POST -H "Content-Type: application/json" -d @FILENAME DESTINATION 요청보낼주소

-외부 서비스를 curl로 요청해서 service로 등록하는 방법 : curl -X PUT -d '{"Datacenter":"dc1", "Node":"naver", "Address":"www.naver.com", "Service":{"Service":"shop", "Port":80}}' http://127.0.0.1:8500/v1/catalog/register
