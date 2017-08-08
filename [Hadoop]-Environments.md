# Hadoop's Environment

File Name | Purpose
-----|-----
hadoop-env.sh | 하둡을 실행하는 shell에서 필요한 환경변수 설정<br>hadoop home directory/bin의 shell이 이 파일을 사용<br>JDK 경로, classpath, daemon 실행옵션 등 환경변수 설정가능
masters | 보조네임노드를 실행할 서버 설정
slaves | 데이터노드를 실행할 서버 설정
core-site.xml | HDFS와 MR에서 공통적으로 사용할 환경 정보 설정<br>[core-default.xml](env-path.md#core-default)을 override한 것<br>이 파일에 설정값이 없으면 core-default.xml에 설정된 기본값 사용
hdfs-site.xml | HDFS에서 사용할 환경정보 설정<br>[hdfs-default.xml](env-path.md#hdfs-default)를 override한 것<br>이 파일에 설정값이 없으면 hdfs-default.xml에 설정된 기본값 사용
mapred-site.xml | MR에서 사용할 환경정보 설정<br>[mapred-default.xml](env-path.md#mapred-default)을 override한 것<br>이 파일에 설정값이 없으면 mapred-default.xml에 설정된 기본값 사용