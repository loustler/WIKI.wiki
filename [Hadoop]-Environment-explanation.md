# List
 - [env-path](env-path.md)
 - [environment](environment.md)

# hadoop-env
 Hadoop daemon을 실행할 수 있게 도와줌

**Hadoop daemon option**

 Daemon Name | Parameter
 ------|-----
 NameNode | HADOOP_NAMENODE_OPTS
 DataNode | HADOOP_DATANODE_OPTS
 SecondaryNameNode | HADOOP_SECONDARYNAMENODE_OPTS
 JobTracker | HADOOP_JOBTRACKER_OPTS
 TaskTracker | HADOOP_TASKTRACKER_OPTS
<br><br>
**Hadoop option**

Parameter | explain
-----|-----
HADOOP_CLASSPATH | MR을 실행할 때 Third-party library을 사용할 때 classpath
HADOOP_HEAPSIZE | Hadoop Daemon에서 사용할 Memory Size<br>default : 1GB(1,000MB)
HADOOP_SSH_OPTS | Hadoop Cluster간 SSH 연결할 때 추가로 사용할 Options
HADOOP_LOG_DIR | Hadoop Daemon에서 생성되는 Log를 저장할 Directory<br>값이 없으면 {Hadoop Home Directory}/logs 사용
HADOOP_SLAVES | DataNode가 등록된 file path<br>default : {Hadoop Home Directory}/conf/slaves
HADOOP_MASTER | SecondaryNameNode가 등록된 file path<br>default : {Hadoop Home Directory}/conf/masters

## WARNING
 1. NameNode의 HEAPSIZE를 변경할 시 SecondaryNameNode의 HEAPSIZE도 같이 변경해줘야 함
    - SecondaryNameNode가 요구하는 HEAPSIZE가 NameNode가 요구하는 HEAPSIZE와 동일하기 때문

# core-default
```
<configuration>
  <property>
    <name>fs.default.name</name>
    <value>hdfs://localhost:9000</value>
  </property>
  <property>
    <name>hadoop.tmp.dir</name>
    <value>~/hadoop/hadoop-data</value>
  </property>
</configuration>
```

1. fs.default.name
 - HDFS의 기본 이름을 의미, URI 형태로 사용
 - 기본값은 `file://` 이지만 실제로는 `hdfs://localhost:9000`과 같이 사용
 - DataNode는 작업 실행을 위해 반드시 NameNode의 주소를 알고 있어야 함
 - NameNode로 heartbeat나 block report를 보낼 때 이 값을 참조
2. hadoop.tmp.dir
 - hadoop에서 발생하는 데이터를 보관하기 위한 임시 저장소
 - default : `/tmp`
 - `/`의 용량이 충분하면 이대로 사용하고 부족하면 변경

# hdfs-default
```
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  <property>
  <property>
    <name>dfs.http.address</name>
    <value>localhost:50070</value>
  <property>
  <property>
    <name>dfs.secondary.http.address</name>
    <value>localhost:50090</value>
  <property>
</configuration>
```

1. dfs.replication
 - HDFS에 저장될 데이터의 복제본 개수
 - 1 : 가상분산모드, 3 : 완전분산모드
1. dfs.http.address
 - NameNode용 웹서버의 주소값
 - default : 0.0.0.0:50070
 - 완전분산모드일 경우에 반드시 설정해야 함(SecondaryNameNode가 NameNode에 접속을 못함)
1. dfs.secondary.http.address
 - SecondaryNameNode용 웹서버 주소값
 - default : 0.0.0.0:50090

# mapred-default
```
<property>
  <name>mapred.job.tracker</name>
  <value>localhost:9001</value>
</property>
```

1. mapred.job.tracker
 - JobTracker daemon 주소
 - DataNode에서 이 주소로 MR작업을 함