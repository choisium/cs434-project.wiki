## Data Structure
- WorkerInfo
  - id: Int
  - ip: String
  - port: Int
  - keyRange: (String, String). 각 string은 길이 10짜리. 각각 커버해야 하는 범위를 keyRange._1 이상, keyRange._2 이하

## package network
### Master(main)
### Worker(main)
### NetworkServer
### NetworkClient
### FileServer
### FileClient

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
