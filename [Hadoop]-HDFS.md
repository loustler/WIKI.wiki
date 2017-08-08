# HDFS
Hadoop Distributed File System을 줄여서 HDFS라고 함

기존의 분산 파일 시스템(Distributed File System) 중 가장 범용적으로 사용하는 것을 정리하면

대용량 파일 시스템 | 특징
-----|-----
DAS<br>(Direct-Attached Storage) | - 서버에 직접 연결된 storage(외장HDD로 이해)<br>- 여러개의 HDD를 장착할 수 있는 외장 케이스를 이용함
NAS<br>(Network-Attached Storage) | - 일종의 파일서버<br> - 별도의 운영체제 사용<br> - 파일 시스템을 안전하게 공유가능<br> - 주로 첨부파일이나 이미지같은 데이터를 젖아하는데 많이 사용
SAN<br>(Storage Area Netowrk) | - 수십~수백대의 SAN storage를 데이터 서버에 연결해 총괄적으로 관리해주는 네트워크<br> - DAS의 단점을 극복하기 위해 개발<br> - 현재 이 기법이 시장의 절반 이상<br> - DBMS와 같이 안정적이고 빠른 접근이 필요한 데이터를 저장하는데 사용

위의 기존의 대용량 파일 시스템들과 가장 큰 차이점은

> 저사양 서버를 이용해 storage를 구성할 수 있다

그러나

> 기존의 대용량 파일 시스템을 완전히 대체하는 것은 아님

# HDFS's goals
 1. [장애복구](#hardware-failure)
 1. [스트리밍 방식의 데이터 접근](#streaming-data-access)
 1. [대용량 데이터 저장](#large-data-sets)
 1. [데이터 무결성](#simple-coherency-model)

## Hardware Failure
  - 구성하는 분산 서버에는 다양한 장애가 발생할 수 있음
    - 하드디스크의 오류로 데이터 저장 실패
    - 디스크 복구가 불가능한 경우 데이터의 유실
    - 특정 분산 서버에 대한 네트워크 차단
  - 장애를 빠르게 감지하고, 대처할 수 있게 설계됨
    - HDFS에 데이터 저장시 복제 데이터도 함께 저장되 데이터 유실 방지
    - 분산 서버간에 주기적으로 상태 체크를 통해 빠른 시간 내 장애를 인지하고 대처할 수 있게 지원

## Streaming Data Access
  - 클라이언트의 요청을 빠른 시간 내에 처리하는 것보다 **동일한 시간 내에 더 많은 데이터를 처리하는 것**을 목표로 함
    - **랜덤 방식의 데이터 접근을 고려 하지 않음**
  - 스트리밍 방식으로 데이터에 접근하도록 설계
    - 끊김없이 연속된 흐름으로 데이터에 접근

## Large Data Sets
  - 하나의 파일이 GB ~ TB 이상의 크기로 저장될 수 있게 설계
    - 높은 데이터의 전송 대역폭 지원
    - 하나의 클러스터(cluster)에서 수백 대의 노드(node)를 지원할 수 있음
    - 하나의 인스턴스(instance)에서 수백만개 이상의 파일 지원

## Simple Coherency Model
  - 데이터의 일관성을 의미
    - 데이터의 입력이나 변경 등을 제한해 데이터의 안정성을 저해하는 요소를 막음
  - 한 번 저장한 데이터는 더는 수정할 수 없고 읽기만 가능함
    - 데이터 무결성 유지
  - 데이터 수정은 불가능하지만 파일의 이동, 삭제, 복사 할 수 있는 interface 제공
    - 하둡 2.0 α version부터 저장된 파일에 append가 가능

# Architecture
  HDFS는 **블록 구조의 파일 시스템**으로 **특정 크기의 블록으로 나누어 분산된 서버에 저장**함.<br>
  기본은 **64MB**이로 설정되어 있고 하둡 환경설정파일에서 얼마든지 변경할 수 있음.<br>
  default가 64MB인 이유는

  1. [disk seek time의 감소](#disk-seek-time)
  1. [namenode의 metadata 크기 감소](#namenodes-metadata)
  1. [client와 namenode의 통신 감소](#transfer)

  HDFS는 기본적으로 3개씩 블록의 복제본을 저장함

  특정 서버의 하드디스크가 고장이 나도 다른 서버에 복제되어 있는 블록을 이용해 데이터를 조회할 수 있음

  만약 기본 블럭크기(2.0+ = 128MB, 2.0- = 64MB)보다 작으면 해당 파일 사이즈만큼만 디스크 공간 차지

## disk seek time
  > 디스크의 탐색시간 = seek time(데이터 섹터 위치 검색시간) + search time(데이터 섹터에 도달하는 시간)

  하둡이 개발됐던 시기의 일반적인 desk seek time = `10ms`, disk transfer Bandwidth = `100MB/s`

  HDFS는 seek time이 disk transfer Bandwidth 의 **1%**만 사용하는데 주안점을 둠

  그래서 100MB에 근접한 `64MB`를 사용함

  > 하둡 2.0 부터는 128MB로 기본 블럭크기가 증가함

## namenode's metadata
  namenode는 블록의 위치, 파일명, 디렉토리 구조, 권한 정보와 같은 metadata 정보를 heap memory에 저장하고 관리

  100MB의 파일을 저장할 경우 HDFS는 두 블록의 메타데이터만 저장하면 됨.<br>
  (64MB : default로 할당되고, 나머지 36MB를 할당하여 두 개의 블록으로 나뉨)

  그러나 보통 파일 시스템의 블록 크기가 **4k ~ 8k**이기 때문에 동일 크기의 파일을 저장할 경우 더 많은 metadata가 생성됨

  일반적으로 100만 개의 블록을 저장할 경우 heap memory는 1GB가 필요함

  블록 크기가 작으면 많은 블록을 생성하여 파일을 관리하여야하므로 더 많은 heap memory를 사용하게 됨

## transfer
  client가 HDFS에 저장된 파일에 접근할 때 namenode에서 해당 파일을 구성하는 블록의 위치를 조회함

  client는 streaming 방식으로 data를 읽고 쓰기 때문에 특별한 경우를 제외하고는 namenode와 통신할 필요가 없음

# NameNode

  HDFS는 Master-Slave Architecture<br>
  `Master Server == NameNode` <br>
  `Slave Server == DataNode` <br>

 - [metadata 관리](#metadata-management)
 - [datanode 모니터링](#datanode-monitoring)
 - [블록관리](#block-management)
 - [client 요청 접수](#responds-client-request)

## matadata management
  - 파일 시스템 유지를 위한 metadata 관리
    - metadata
      - 파일 시스템 이미지
        - 파일명
        - directory
        - 크기
        - 권한
      - 파일에 대한 블록 매핑 정보

 빠른 응답을 위해 이런 metadata를 memory에 전체를 loading해서 관리

## datanode monitoring
  - datanode는 namenode에 3초마다 heartbeat 메시지를 전송
    - heartbeat
      - datanode status
      - datanode 블록 목록
  - namenode는 heartbeat를 이용해 datanode의 실행 상태와 용량 monitoring
    - 일정시간동안 heartbeat를 전송하지 않으면 장애가 발생한 서버로 판단

## block management
  - 장애가 발생한 datanode를 발견하면 해당 datanode의 블록을 새로운 datanode로 복제
  - 용량이 부족한 datanode가 있으면 용량에 여유가 있는 datanode로 블록을 이동
  - 블록의 복제본 수 관리
    - 복제본 수와 일치하지 않는 블록이 발견되면, 블록을 추가로 복제하거나 삭제함

## responds client request
  Client가 HDFS에 접근하려면 반드시 namenode에 먼저 접속해야 함

  HDFS에 파일을 저장할 경우 **기존 파일의 저장 여부**와 **권한 확인 절차**를 걸쳐 저장을 승인

  HDFS에 저장된 파일을 조회하면 **블록의 위치 정보를 반환**

# Datanode
  - client가 HDFS에 저장하는 파일을 로컬 디스크에 유지
  - 로컬디스크에 2가지 종류의 파일이 저장됨
    1. 실제 데이터가 저장돼 있는 raw data
    1. metadata 파일
      - checksum
      - 파일 생성 일자