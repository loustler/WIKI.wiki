# Data Flow
  MR의 Data Flow

  1.  [map 단계](#map)
  1.  [shuffle 단계](#shuffle)
  1.  [reduce 단계](#reduce)

# Map
 1. [InputSplit](#inputsplit)이라는 고정된 크기의 조각으로 분리
 1. 만들어진 `InputSplit`은 `Map Task`의 입력 데이터로 전달됨
 1. `Map Task`는 `InputSplit`의 data를 record 단위(`한 줄씩`) 읽어서 client가 정의한 `map()`을 실행
 1. `map()`은 다음과 같이 정의 될 수도 있음(pesudo성으로 ...)
    - `map(InputKey inputKey, InputValue value, OutputKey outputKey, OutputValue value)`
 1. `Map Task`의 출력 data는 [Task Tracker](mr-architecture.md#tasktracker)가 실행되는 server의 local disk에 저장되며 map의 출력 key를 기준으로 정렬됨
    - [HDFS](hdfs.md)에 저장하지 않는 이유는 중간 데이터이기 때문에 영구적으로 보관할 필요가 없기 때문

## InputSplit
  - 실제로 분리되는 것이 아님
  - 이 과정을 `split` 한다고 함
  - `InputSplit`당 1개의 [Map Task](mr-architecture.md#map-task-and-reduce-task)가 생성
  - HDFS의 블록 크기를 기준으로 생성
    - 파일 유형과 압축 형식에 따라 `split`이 지원되지 않는 경우도 있음

# Shuffle

# Reduce
 1.
 1.