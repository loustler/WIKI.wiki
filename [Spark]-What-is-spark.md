# What is spark

범용적이면서도 빠른 속도로 작업을 수행할 수 있도록 설계한 cluster용 연산 플랫폼

## Speed
다양한 연산 모델을 효과적으로 지원하는 MapReduce 모델을 interactive query나 streaming 처리 등이 가능하도록 확장

속도를 높이기 위해 제공하는 중요한 기능 중 하나는 연산을 메모리에서 수행하는 것이지만,

메모리가 아닌 디스크에서 실행되더라도 MapReduce보다 월등한 성능을 보여줌

## General
기존에 각각 분리되어 있던 분산 시스템에서 돌아가던 batch application, iterative algorithm, interactive query, streaming 같은 

작업을 동시에 커버할 수 있게 설계되었음

이런 workload를 단일 시스템에서 지원함으로써 실제 데이터 분석 pipeline에서도 서로 다른 형태의 작업을 쉽고 저비용으로 연계할 수 있게 해줌

게다가 기존의 다양한 시스템을 유지보수하는 관리 비용 또한 줄여줌 


스파크는 고수준에서 접근하기 쉽게 설계되어 있어 파이썬, 자바, 스칼라, SQL API 및 강력한 라이브러리를 내장해 지원함

Hadoop cluster나 Cassandra 등 어떤 Hadoop data source에도 접근 가능