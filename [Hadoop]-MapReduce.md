# MR
HDFS와 더불어 Hadoop의 두 요소 중 하나

MR은 HDFS에 저장된 파일을 분산 배치 분석 할 수 있게 해주는 Framework

# What is MR?
 MR은 Map과 Reduce 두 단계로 이루어짐

## Map
 Map은 입력 파일을 한 줄씩 읽어서 data를 transformation

 transformation strategy 규칙을 자유롭게 정의

 한 줄에 하나의 data가 출력

 `(k1, v1)  ->  list(k2, v2)`

 Map은 키(`k1`)와 값(`v1`)으로 구성된 data를 입력받아 가공하고 분류하여 새로운 키(`k2`)와 값(`v2`)으로 구성된 목록 출력

 > `map()`이 반복 수행되다 보면 새로운 키(`k2`)를 가진 여러 개의 data가 생성됨

## Reduce
 Reduce는 [Map](#map)의 결과 data를 aggregation

 `(k2, list(v2))  ->  (k3, list(v3))`

# Data Flow
  not yet