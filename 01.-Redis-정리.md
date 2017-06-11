## REDIS 설치 정보 정리
 - Redis 버전 :redis-3.2.0
 - 사용 포트 : 6397
 - 클러스터 모드 아님
 - 설치 중 tcl 모듈 설치 했음

## 설치 방법
 1. ANS65 서버로 'redis-3.2.0.tar' 파일 업로드, 압축 해제
    - redis-3.2.0 디레토리를 redis로 링크 걸어줌
 2. make (make 후 make test로 추가 모듈이 필요 없는지 확인)
    - 그냥 사용하려면 여기까지만 해도 사용할 수 있음. ../redis/src 디렉토리를 path 경로에 추가하면 됨
 3. make install
 4. redis 디렉토리 아래의 utils 디렉토리로 이동, install_server.sh 쉘 실행 (자동 설치 스크립트)
    - install_server.sh 실행 후 그냥 엔터만 누르면 자동으로 설치, 실행
 5. 설정파일 수정
    - 그냥 실행하면 외부에서 redis로 접근 불가, bind 변수에 IP 추가 필요
    - 설정 파일 : **/etc/redis/6379.conf** 
    - 설정 파일의 bind 변수 => bind 127.0.0.1 **192.168.0.175**
 6. Redis 시작, 종료 방법
    - 시작 : service redis_6379 start
    - 종료 : service redis_6379 stop

## CLI 접근 방법
 - install_server.sh 실행했으므로 /usr/local/bin/ 디렉토리 아래 redis-server, redis-cli 두 개의 명령 사용 가능
 - redis-cli 명령 실행하면 바로 redis 사용 가능
 - 사용 예 :
 ![image](https://cloud.githubusercontent.com/assets/5468249/16035414/f44c7b14-3251-11e6-8f15-0836f144c06a.png)

 - 다른 서버 접근 시 cli 사용 방법 
    - $ redis-cli -h [IP ot hostnam] -p [PORT] => 기본 포트인 6379 사용한 경우 포트는 생략 가능
    - $ redis-cli -h 192.168.0.175
- 사용 예 : 
 ![image](https://cloud.githubusercontent.com/assets/5468249/16035474/4c410754-3252-11e6-9c1a-d77d5d94d3d1.png)
