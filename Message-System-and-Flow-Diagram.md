## Messages
| Message | Direction | When | Content |
| --- | --- | --- | --- |
| ConnectSuccessMessage | Master -> A Worker | Worker에서 Channel을 열었을 때, Master에 연결된 Worker의 수가 아직 부족할 경우 | None |
| ConnectFailMessage | Master -> A Worker | Worker에서 Channel을 열었을 때, Master에 연결된 Worker의 수가 이미 다 찼을 경우 | None |
| SampleMessage | A Worker -> Master | Worker에서 ConnectSuccessMessage를 받은 뒤 | Sample data(~1MB) |
| KeyRangeMessage | Master -> All Workers | 모든 worker들로부터 SampleMessage를 받아 그로부터 key range를 계산한 뒤 | Workers IP and key ranges |
| PartitionDoneMessage | A Worker -> Master | Worker에서 전달받은 key range에 따라 sort, partition을 끝낸 뒤 | None |
| ShuffleStartMessage | Master -> All Workers | 모든 worker들로부터 PartitionDoneMessage를 받은 뒤 | None |
| ShuffleMessage | A Worker -> Another Worker | Master로부터 ShuffleStartMessage를 받은 이후 | Partition data(~25MB) |
| MergeDoneMessage | A Worker -> Master | 다른 모든 worker들로부터 ShuffleMessage를 받아 merge를 끝낸 뒤 | None |
| TerminationMessage | Master -> All Workers | 모든 worker들로부터 MergeDoneMessage를 받은 뒤 | None |


## Flow Diagram
![Flow Diagram](https://user-images.githubusercontent.com/35210772/141291993-e411c941-8afd-4081-af84-318ec602d0d7.png)