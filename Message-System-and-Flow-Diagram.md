## Messages
[Message Specification](https://www.notion.so/choisium/Message-Specification-bca93322319d459d87211adfab2f137a?showMoveTo=true&saveParent=true)
(11/25)
- html이나 markdown 방식으로 table을 만들기 어려워서 notion으로 작성함.
- grpc 기준으로 작성할 protobuf의 스펙.

## Module Diagram
![Module Structure](https://user-images.githubusercontent.com/35210772/143457335-9307bd3a-74a4-46e8-8d1b-c3a1a8ff8b31.png)

- 모듈에 대한 자세한 내용은 [Package & Module](https://github.com/choisium/433-project/wiki/Package-&-Module) 참고

## Flow Diagram
![Flow Diagram](https://user-images.githubusercontent.com/35210772/143457344-58f5e9a2-736a-4c8b-bb6a-0313e6bd67ff.png)
(11/25)
- 모듈 구조를 반영하여 Flow Diagram 업데이트.
- Worker state를 없애고 Master state만 둠.
  - Master 쪽에서는 worker request에 대한 response를 보낼 때, state에 따라 달라지는 부분이 생김
  - Worker 쪽에서는 모든 action이 blocking으로 sequential하게 수행될 예정이라 state가 필요 없다고 생각