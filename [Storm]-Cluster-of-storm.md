# Cluster
 Cluster는

 1.  [Nimbus](#nimbus)
 1.  [Supervisor](#supervisor)
 1.  [Zookeeper](#zookeeper)

로 이루어져 있다.

## Nimbus
  **Master node**로 **주요 설정 정보** 를 가지고 있음<br>
  `Nimbus`를 통해 작성한 `Topology`를 `Supervisor` node로 deploy<br>
  Storm에서는 중앙에 하나의 `Nimbus` node만 유지함

## Supervisor
  실제로 작업을 수행하는 `Worker` node<br>
  `Nimbus`로부터 `Program`(Topology?)을 받아서 탑재하고<br>
  `Nimbus`로부터 배정된 작업을 실행함<br>
  하나의 cluster에는 여러 개의 `Supervisor` node를 가질 수 있음.<br>
  이를 통해 여러 개의 server로 작업을 분산 처리함

  > 하나의 서버에 하나의 `Supervisor`만 설치하는 것을 권장<br>
    (물리서버에 대한 작업을 관리하는 역할이기 때문)

## Zookeeper
  여러 개의 `Supervisor`를 관리하기 위해 `Zookeeper`를 통해 각 node의 상태를 monitoring<br>
  , 작업 `status` 공유