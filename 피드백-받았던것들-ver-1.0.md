### Load Balance Rule
ribbon load balancing rule에 대한것 - https://github.com/Netflix/ribbon/wiki/Working-with-load-balancers
1. RoundRobinRule
2. AvailabilityFilteringRule - 이 규칙은 "회로가 트립 된"것으로 간주되거나 높은 동시 연결 수를 가진 서버는 건너 뜁니다.
기본적으로 RestClient가 마지막 세 번 동안 연결하지 못하면 인스턴스가 회로를 트립합니다.
3. WeightedResponseTimeRule - 평균 응답 시간에 대한 가중치를 실어서 결정



