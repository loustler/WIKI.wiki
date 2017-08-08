# MR's Architecture
  MR은 개발자가 분석 로직을 구현하는 데 집중하게 해주고,

  데이터에 대한 분산과 병렬처리를 framework가 전담함

# System
```
                      | (client)  |
                        |     |
          request job   |     | sync job status and result
                        |     |
  Master server ->  |  Job Tracker  |
        |                   /|\                   |
        |         _________/ | \_________         |
        |        /           |           \        |
        |       /            |            \       |
  | task tracker |   |  task tracker | |  task tracker | <- slave server
  |      /\      |   |       /\      | |       /\      |  
  |     /  \     |   |      /  \     | |      /  \     |  
  | |task| |task||   | |task|  |task|| | |task| |task| |
  ----------------    ----------------  ----------------
```

## Client
 사용자가 실행한 MR 프로그램과 Hadoop MR API를 의미

## JobTracker
 Client가 Hdoop으로 실행을 요청하는 MR은 `Job`이라는 하나의 작업 단위로 관리

 Hadoop Cluster에 등록된 전체 Job의 Schedule 관리 및 Monitoring

 전체 Hadoop Cluster에서 하나의 Job Tracker가 실행<br>

 > 보통 Hadoop의 namenode server에서 실행되나 반드시 namenode server에서 실행할 필요는 없음

### work

 1. Client가 새로운 job을 request하면 job을 처리하기 위해 몇 개의 map과 reduce를 실행할 지 계산
 1. 계산된 map과 reduce를 어떤 [TaskTracker](#tasktracker)에서 실행할 지 결정 후 할당(allocate)
 1. `TaskTracker`는 할당받은 job(MR)을 실행시킴
 1. `heartbeat` method로 network 통신을 하면서 `TaskTracker의` 상태와 작업 실행 정보를 주고받음
 1. `TaskTracker에` 장애가 발생하면 다른 대기 중인 `TaskTracker에` 재할당

## TaskTracker
 client가 설정한 MR 실행하며 Hadoop의 datanode에서 실행되는 `daemon`

## work
  1.  [JobTracker](#jobtracker)의 요청을 받음
  1.  `JobTracker`가 요청한 map과 reduce의 개수만큼 `MapTask`와 `Reduce Task`를 생성
  1.  `Map Task`와 `Reduce Task`가 생성되면 새로운 JVM을 구동해 `Map Task`와 `Reduce Task`를 실행
  1.  JVM은 재사용할 수 있게 설정 가능

### Map Task and Reduce Task
  client가 설정한 map과 reduce 를 의미

### Notice
  혹시 서버가 부족해서 single datanode 일지라도 여러 개의 JVM을 실행해 동시에 실행함