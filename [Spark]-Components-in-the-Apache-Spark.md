# Components in the Apache Spark
![Spark Components](../blob/master/images/spark/spark_components.png)

## Spark core 
job schedule, memory management, failback, connection with storage의 기본적인 기능으로 이루어짐

탄련적인 분산 데이터 세트인 RDD(Resilient Distributed Dataset)을 정의하는 API의 기반이 되며, 주된 Spark programming의 추상화 구조

RDD는 여러 컴퓨토 노드에 분산되어 있으면서 병렬 처리될 수 있는 아이템들의 모음을 표현함

## Spark SQL
정형 데이터를 처리하기 위한 패키지

SQL뿐 아니라 Hive table, Parquet, JSON 등 다양한 데이터 소스를 지원함 

특히 Hive의 SQL 변형을 써서 데이터에 질의를 보낼 수 있음

단순히 SQL 인터페이스를 제공하는 것 이상으로 SQL과 복잡한 분석 작업을 서로 연결할 수 있도록 지원함 (since 1.0)

## Spark Streaming
Realtime data stream을 처리할 수 있게 해주는 component

Realtime data stream에는 log나 status update message들이 저장되는 queue 같은 것도 해당된다

Spark Core의 RDD API와 거의 일치하는 형태의 data stream 조작 API를 지원

memory나 disk에 있는 data를 다루든 realtime data stream이든 서로 바꾸면서 사용해도 혼란이 없게 처리해줌

Spark Core와 동일한 수준의 장애관리, 처리량, 확장성을 지원하도록 설계되어 있음

## MLib
Spark는 MLib라는 일반적인 ML 기능들을 가지고 있는 라이브러리와 함께 배포됨

MLib는 classification, regression, clustering, collaborative filtering 등의 다양한 타입의 ML algorithm 뿐만 아니라,

모델 평가 및 외부 데이터 불러오기 같은 기능도 지원

gradient descent 최적화 알고리즘 같은 몇몇 저수준의 ML 핵심 기능들도 지원

이 기능들은 전체 Cluster를 사용하며 실행되도록 설계되어 있음

## GraphX
Graph를 다루기 위한 라이브러리이며, 그래프 병렬 연산을 수행

Spark RDD API를 확장하였으며, 각 edge나 vertex에 임의의 속성을 추가한 지향석 graph를 만들 수 있음

또 graph를 다루는 다양한 method와 일반적인 graph alogirthms(페이지 랭크, 삼각형 세기)의 라이브러리를 지원

## Cluster manager
Spark는 1개의 node에서 수천개의 node까지 효과적으로 성능을 확장할 수 있도록 만들어졌음

유연성을 극대화하면서 이를 달성하기 위해 Spark는 hadoop의 YARN, Apache Mesos, Spark에서 지원하는 가벼운 구현의 cluster manager인

Standalone Scheduler 등 다양한 cluster manager 위에서 동작할 수 있음