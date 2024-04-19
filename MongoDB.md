## Document Database
MongoDB는 문서 지향(Document-Oriented) 데이터베이스 시스템이다.
문서는 "field : value" 쌍으로 구성된 데이터 구조로 JSON 객체와 유사하다. value에는 다른 documents, arrays 및 문서의 배열(arrays of documents)을 포함할 수 있다.
![image](https://github.com/low-hill/Knowledge/assets/6086626/0fc36eac-4a75-4909-bb30-ddd5c6ce1b8e)

## 장점
* Embedded documents와 배열의 사용으로 비용이 많이 드는 조인을 줄일 수 있다
* 스키마가 유연하고 확장성이 뛰어남


## Collections, Views, On-Demand Materialized Views를 지원
* MongoDB는 documents를 collection에 저장한다. 
  * collection은 RDB의 테이블과 유사하다.
* Read-only View (MongoDB 3.4 버전부터 지원)
* On-Demand Materialized View (MongoDB 4.2 버전부터 지원)
  * 요청 시 머티리얼라이즈된 뷰는 쿼리 실행 시점에 실제 데이터를 생성하는 뷰이다. 이를 통해 MongoDB는 관계형 데이터베이스의 뷰 기능을 지원하면서도 문서 지향 모델의 장점을 활용할 수 있다. 뷰와 컬렉션을 적절히 사용하면 복잡한 쿼리를 단순화하고 특정 데이터 모델링이 가능합니다.

## MongoDB의 주요 기능
* 높은 성능
  * embedded data models의 지원으로 데이터베이스 시스템의 I/O 줄임
  * 인덱스로 빠른 쿼리를 지원하며 embedded documents와 배열의 키를 포함할 수 있음

## Query API
* MongoDB 쿼리 API는 CRUD뿐만 아니라 다음을 지원합니다:
  * 데이터 집계
  * 텍스트 검색 및 지리공간 쿼리

## 고가용성




Reference
* [MongoDB 메뉴얼](https://www.mongodb.com/docs/manual/introduction/)