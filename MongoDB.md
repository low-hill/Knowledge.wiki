## Document Database
MongoDB는 문서 지향(Document-Oriented) 데이터베이스 시스템이다.
문서는 "field : value" 쌍으로 구성된 데이터 구조로 JSON 객체와 유사하다. value에는 다른 documents, arrays 및 문서의 배열(arrays of documents)을 포함할 수 있다.
![image](https://github.com/low-hill/Knowledge/assets/6086626/0fc36eac-4a75-4909-bb30-ddd5c6ce1b8e)

## RDBMS와의 구조 비교
RDBMS vs MongoDB 구조 비교

|RDBMS    |      MongoDB|
|------------|--------------|
|Database    |  Database    |
|Table       |  Collection |
|Row         |  Document |
|Column      |  Field |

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
* MongoDB 쿼리 API는 CRUD뿐만 아니라 다음을 지원한다:
  * 데이터 집계
  * 텍스트 검색 및 지리공간 쿼리

## 성능과 가용성을 극대화하기 위해 두 가지 핵심 기술
### Replication: 데이터 가용성과 내구성 확보
* MongoDB의 복제를 담당하는 replica set은 다음을 제공한다:
자동 장애 조치 (automatic failover)
데이터 중복성 (data redundancy)
replica set은 동일한 데이터 세트를 유지관리하는 MongoDB 서버 그룹으로, 중복성을 제공하고 데이터 가용성을 높인다.

### Sharding: 수평 확장성
MongoDB에서 대용량 데이터베이스를 수평 확장하기 위한 기술로, 데이터를 여러 서버에 분산 저장하여 처리 성능을 높이는 방법입니다. 이는 특히 데이터의 크기나 처리량이 커짐에 따라 성능 병목을 방지하는 데 매우 유용합니다.
#### 핵심 개념
Shard: 데이터의 실제 저장 위치. 각 샤드는 전체 데이터의 일부를 저장하며, 독립적인 서버로 구성될 수 있습니다.
Mongos: 클라이언트와 샤드 간의 인터페이스로, 클라이언트의 요청을 적절한 샤드로 라우팅하는 역할을 합니다.
Config Servers: 샤드 간의 메타데이터를 관리하는 서버로, 데이터 분배 정보를 저장합니다.
````mermaid
graph TD
    C[Config Servers] --> R[Router mongos]
    R --> S1[Shard 1]
    R --> S2[Shard 2]
    R --> S3[Shard 3]
    
    subgraph "Shard 1"
    S1 --> R1P[Replica Set Primary]
    S1 --> R1S1[Replica Set Secondary]
    S1 --> R1S2[Replica Set Secondary]
    end
    
    subgraph "Shard 2"
    S2 --> R2P[Replica Set Primary]
    S2 --> R2S1[Replica Set Secondary]
    S2 --> R2S2[Replica Set Secondary]
    end
    
    subgraph "Shard 3"
    S3 --> R3P[Replica Set Primary]
    S3 --> R3S1[Replica Set Secondary]
    S3 --> R3S2[Replica Set Secondary]
    end
````

## 다중 스토리지 엔진 지원
* WiredTiger 스토리지 엔진(암호화 포함)
* 인메모리 스토리지 엔진

## collection 
* db.collection_name.drop()
* db.collection_name.deleteMany({})
  * db.users.deleteMany({ age: { $lt: 30 } })
  * db.users.deleteMany({ createdAt: { $gte: new Date('2022-01-01') } })


## 설계 시 고려사항
* 컬렉션 설계
  * 논리적 그룹화
  * 접근 패턴 고려
  * 인덱싱 전략
* 도큐먼트 설계
  * 데이터 접근 패턴
  * 업데이트 빈도
  * 관계 모델링
* 성능 최적화
  * 적절한 인덱스 설정
  * 도큐먼트 크기 관리
  * 효율적인 쿼리 설계

Reference
* [MongoDB 메뉴얼](https://www.mongodb.com/docs/manual/introduction/)