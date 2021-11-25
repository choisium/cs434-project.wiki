## Overall structure
![module_structure](https://user-images.githubusercontent.com/35210772/143387459-85098c0d-5b7b-441c-a758-8206826f2d7f.png)

## package message
- connection.proto
  - master-worker 통신에 사용되는 message들을 정의
- shuffle.proto
  - worker-worker 통신에 사용되는 message들을 정의

## package commmon
- WorkerInfo
  - worker info를 저장하는 class
  - 포함되는 정보
    - id: Int
    - ip: String
    - port: Int
    - keyRange: (String, String). 각 string은 길이 10짜리. 각각 커버해야 하는 범위를 keyRange._1 이상, keyRange._2 이하

## package network
### Master(main)
- Master server의 주요 로직이 수행됨.
- NetworkServer를 가지고, worker의 NetworkClient로부터 받은 request를 처리해 response를 보냄.
### Worker(main)
- Worker server의 주요 로직이 수행됨.
- NetworkClient를 가지고, master의 NetworkServer로 request를 보냄
- FileClient를 가지고, 다른 worker의 FileServer로 request를 보냄
- FileServer를 가지고, 다른 worker의 FileClient로부터 받은 request를 처리해 response를 보냄
### NetworkServer
- Master-Worker connection에 사용되는 서버.
- master가 1개의 instance를 가진다.
- connection.proto의 ConnectionGrpc의 rpc들을 구현한다.
### NetworkClient
- Master-Worker connection에 사용되는 클라이언트.
- 각 worker가 1개의 instance를 가진다.
### FileServer
- Worker-Worker shuffling에 사용되는 서버.
- 각 worker가 1개의 instance를 가진다.
- shuffle.proto의 ShuffleGrpc의 rpc들을 구현한다.
### FileClient
- Worker-Worker shuffling에 사용되는 클라이언트.
- 각 worker가 1개의 instance를 가진다.

## package sorting
### InputFileHandler  
기능  
1. input file을 생성하는 함수  
2. input file을 읽어오는 함수  
3. (sorting 과정에서 생성되는 file을 만드는 함수)  
### Sampling
기능  
1. input file로부터 일부 값을 가진 파일을 만들고, sample file path를 리턴하는 함수  

network)  
sampling(): sampled file의 path(string)  

### Pivoting
기능  
1. 여러 sample file들로부터 distribution을 구하고, worker 별 key range를 리턴하는 함수  

network)  
pivoting(sample file의 path list, worker의 수): worker별 key range 정보  

### Sorting & Partition
기능  
1. 각 input file들을 sorting하는 함수  
2. sorting된 input file을 key range에 맞게 partitioning하는 함수  

network)  
sorting(worker들의 key range 정보): sorted & partitioned file path들  
여기서 return은 각 worker별로 보내야 하는 file들의 정보  

### Merge
기능  
1. 각각 sorting된 input file들을 merge하는 함수  

network)  
merge(머지해야 할 file path들): Unit / 끝난 여부
