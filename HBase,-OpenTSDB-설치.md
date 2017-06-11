
### Hbase 설치 정보
 - 설치 서버 : ANS65(192.168.0.175)
 - 설치 버전 : 1.3.0
 - 설치 경로 : /home/troi/troi_package/apps/hbase
 - troi 계정으로 설치
 - 설치 방법
	1. 다운로드 (http://www.apache.org/dyn/closer.cgi/hbase/)
	2. 서버에서 압축 해제
	3. conf/hbase-site.xml 파일 수정
	 - hbase 데이터 저장 경로, zookeeper 접속 정보 등을 설정 (HDFS 없이 아주 기본적인 구성)
```
		 <configuration>
			<property>
					<name>hbase.rootdir</name>
					<value>file:///Data/hbase_repo</value>
			</property>
			<property>
					<name>hbase.zookeeper.property.dataDir</name>
					<value>/Data/hbase_repo/zookeeper</value>
			</property>
			<property>
					<name>hbase.zookeeper.quorum</name>
					<value>192.168.0.48</value>
			</property>
		</configuration>
```
 - 실행
	bin/start-hbase.sh
 - 종료
	bin/stop-hbase.sh
 - zookeeper 없어도 되지만 OpenTSDB 사용해야 하므로 zookeeper 설정


### OpenTSDB 정보
 - 설치 서버 : ANS65(192.168.0.175)
 - 설치 버전 : 2.2.2
 - 설치 경로 : /home/troi/troi_package/apps/opentsdb
 - root 계정으로 설치 - root 계정으로 설치해야만 로그 설정 가능(설정 수정하면 되지만, 개발서버라 그냥 했음)
 - 설치 방법
	1. opentsdb tar 파일 다운로드 (https://github.com/OpenTSDB/opentsdb/releases)
	    - tar.gz 파일 받아 설치
	2. 설치
	    - 압축 해제
	    - ./build.sh 실행 (root 계정 필요, 로그 때문에 그런듯)
	    - make install <- /usr/bin 아래로 tsdb가 이동하는 듯
	 3. 초기화
		- $ env COMPRESSION=NONE HBASE_HOME=path/to/hbase-1.0.1.1 ./src/create_table.sh
		- HBAS_HOME 경로, 기본 테이블 등을 생성하는 듯
 - 실행
```
    ./build/tsdb tsd --port=4242 --staticroot=build/staticroot --cachedir=/usr/local/data --zkquorum=192.168.0.48 --auto-metric
    -> zookeeper 정보를 저렇게 넣어 주어야 함
```
 - gnuplot 설치 필요 -> 웹에서 그래포 보이려면 설치해야 함
    - yum install gnuplot
 - http://192.268.0.175:4242 <- 접속하면 웹UI로 조회 가능

