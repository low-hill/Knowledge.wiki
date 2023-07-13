### memory 사용량 줄이기
* key 길이 줄이기
   * 키의 수를 미리 예측하자. 만약 키의 수가 백만 레벨에 도달하면 너무 긴 키 이름도 너무 많은 공간을 차지한다. 하여 키는 간단하고 명확하면서 최대한 짧게 정의하는것이 좋다.
   * 예) user:book:12 -> u:bk:12
* bigkey의 저장을 지양
   * bigkey를 대량으로 저장하면 Redis의 메모리가 빨리 늘어나고 해당키를 읽고 쓸 때 성능 문제가 발생한다.
   * String: 10kb 이하
   * List/Hash/Set/ZSet: element 10,000이하
* TTL 설정
   * 만료 시간을 설정하면 Redis에서 데이터를 찾을 수 없을 때 DB에서 Redis에 다시 로드하여 자주 방문되는 데이터만 유지 가능하다.
* maxmemory 및 Eviction Policy 설정
   * 업무 데이터의 양을 미리 예측하여 maxmemory를 설정하여 Redis 메모리 사용을 제한해야 한다.
   * maxmemory 에 지정한 크기보다 커지면 Redis는 사용자가 지정한 Eviction 정책에 따라 저장되어 있는 데이터를 제거한 후, 새로운 데이터를 저장하게 된다
     * LRU: 최근에 방문한 데이터는 남기고 가장 오래된 데이터부터 삭제
       * allkeys-lru : 모든 키를 대상으로 LRU 알고리즘을 적용하여 키를 삭제
       * volatile-lru : EXPIRE SET 안에 있는 키를 대상으로 LRU 알고리즘을 적용하여 키를 삭제
