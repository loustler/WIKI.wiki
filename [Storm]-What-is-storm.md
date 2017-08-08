# Storm
 Streaming 처리에 대표격인 Opensource Framework는

   1. [Apache Storm](http://storm.apache.org/)
   1. [Apache Spark](http://spark.apache.org/)

 가 있다.

 Spark는 최근에 나온 Framework로

  1.  Streaming 처리지원
  1.  분산 컴퓨팅 지원

 등을 한다.

 그러나 아직 Spark는

 > performance 등은 훌륭하나 아직 안정성이 떨어진다

 는 것이 정설이다.<br>
 (작성일 기준: 17.01.03)

## features

  1.  [확장성](#scalable)
  1.  [장애 대응성](#fault-tolerant)
  1.  [메시지 전달 보장](#trident)
  1.  [쉬운 배포](#easy-deploy)
  1.  [다중 언어 지원](#multi-language)
  1.  [다양한 Integration](#integration)

### scalable
  clustering을 이용해 수평으로 확장이 가능함<br>
  BigData Data Stream에 적합한 구조<br>
  초당 100만개의 100bytes message 처리를 할 수 있다고 하니 `1,000,000`/s<br>
  즉, TPS로 환산 하면 `1,000,000`(백만)TPS다.<br>
  [storm one million TPS?](https://storm.apache.org/about/scalable.html)

### fault-tolerant
  `Fault tolerant` structure를 통한 장애 대응 능력<br>
  `ZooKeeper`를 통해 전체 cluster의 status를 감지하면서, 특정 node가 장애가 발생해도 <br>
  system이 전혀 문제 없이 작업을 진행할 수 있음<br>
  장애가 난 node에 할당된 작업은 다른 node에 할당해서 처리<br>
  장애가 발생한 node는 복구 처리를 해줌

### trident
  message 처리에 안정성을 제공<br>
  장애의 유무에 관계없이 유실하지 않고 최소한 한 번 message가 처리될 수 있게 지원<br>
  (1번 이상 같은 message가 중복처리 될 수 있다는 의미이기도 함)<br>
  중복되지 않고 정확하게 1번만 message가 처리되게 하려면 `Trident`를 통해서 <br>
  Storm을 확장하면 할 수 있다.

### easy deploy
  manual에 따르면 deploy와 configuration이 쉬움<br>
  분산 시스템인데 비해 별 어려움 없이 deploy 및 configuration을 할 수 있음<br>

### multi language
  기본적으로는 JVM(Java Virtual Machine)에서 동작<br>
  그러나 `Twitter`의 `Thrift` protocol을 기반으로 하여 다양한 언어로 구현 가능<br>
  `JVM`을 사용하지 않는다면 stdin/stdout을 통해 data를 주고 받을 수 있다.

  - `Java`
  - `Ruby`
  - `Python`
  - `JavaScript`
  - `Perl`
  - ...

### integration
  다양한 solution과 integration을 할 수 있게 지원<br>
  [Storm Integrates](https://storm.apache.org/about/integrates.html)