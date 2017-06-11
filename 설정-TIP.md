### 기본 설정(1MB) 보다 더 큰 데이터 수신하도록 설정 / 코딩
* 기본 설정으로는 kafka consumer는 1MB 정도만 수신 가능
  - 1024 * 1024 bytes (http://kafka.apache.org/documentation.html, fetch.message.max.bytes 조회)
* 1MB 보다 큰 데이터를 수신하기 위해서는 kafka consumer의 설정 수정 필요
* 수정 - kafka 설정 파일
  - kafka/config/consumer.properties 파일에 다음을 추가
  - fetch.message.max.bytes=15728640
  - 최대 15MB를 수신하겠다는 설정
* 코드 - kafka parameter 추가
  - Kafka 인스턴스 생성 시 다음을 추가
  ```
Map<String, String> kafkaParams = new HashMap<String, String>(); // 파라미터 저장하는 Map
kafkaParams.put("fetch.message.max.bytes", "15728640");    // 최대 15MB 수신 설정
  ```