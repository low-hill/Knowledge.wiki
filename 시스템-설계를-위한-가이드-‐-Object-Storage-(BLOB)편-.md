# Object Storage (BLOB)란 무엇인가?

Object Storage, 또는 BLOB (Binary Large Object) 저장소는 방대한 비정형 데이터를 효율적으로 저장하고 관리하도록 설계된 스토리지 유형입니다. 

클라우드 환경에서 대용량 데이터(massive datasets)를 처리하거나 이를 위한 시스템을 설계할 때, Object Storage를 고려하는 것이 필수적입니다. Object Storage는 다음과 같은 대표적인 서비스가 있습니다.

- **Amazon S3** — 가장 광범위하게 사용되는 Object Storage 중 하나로, 대용량 파일을 저장하고 빠르게 검색할 수 있도록 지원하는 Amazon의 Simple Storage Service입니다.
  
- **Google Cloud Storage** — Google이 제공하는 객체 스토리지 서비스로, 대규모 데이터 저장 및 관리를 위한 효율적인 솔루션을 제공합니다.
  
- **Azure Blob Storage** — Microsoft Azure의 Blob Storage 서비스로, 비정형 데이터의 저장과 액세스를 지원하며 클라우드 기반 애플리케이션의 데이터 관리에 최적화된 성능을 제공합니다.

위의 클라우드 서비스들은 모두 대규모 데이터를 효율적으로 저장, 관리할 수 있는 Object Storage를 제공하며, 특히 웹 서비스, 대규모 애플리케이션, 데이터 분석 시스템 등에 최적화되어 있습니다.

# Object에 대해 알아보기

Object는 단순히 하나의 데이터 덩어리로, 이미지, 비디오 또는 전체 가상 머신(Virtual Machine)과 같은 다양한 형태로 존재할 수 있습니다. 각 Object는 다음과 같은 핵심 정보를 함께 가지고 있습니다:

- **고유 식별자 (Unique Identifier)**: 저장소 시스템 내에서 해당 Object의 위치를 나타내는 고유 주소입니다.
  
- **메타데이터 (Metadata)**: Object에 대한 부가 정보를 담고 있으며, 파일명, 유형, 크기, 생성 날짜와 같은 속성들이 포함됩니다. 이는 Object의 특성을 정의하고, 검색 및 관리 작업에 유용한 정보를 제공합니다.

- **데이터 (Data)**: 실제 저장된 바이너리 콘텐츠로, Object 자체의 실질적인 데이터입니다.

이러한 Object 구성 요소를 통해 대용량 데이터를 체계적으로 관리하고, 신속하게 검색하거나 전송할 수 있습니다. Object Storage는 특히 정형화되지 않은 대용량 파일들을 효율적으로 관리해야 하는 빅데이터, 미디어 처리, 클라우드 컴퓨팅 환경에서 강력한 솔루션으로 자리 잡고 있습니다.
***

* [Object Storage (BLOBs) Explained for System Design](https://levelup.gitconnected.com/object-storage-blobs-in-system-design-4d6ddf0241d1)