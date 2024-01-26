### 서버리스란?
서버리스는 개발자가 서버를 관리할 필요 없이 애플리케이션을 빌드하고 실행할 수 있는 클라우드 애플리케이션 개발 및 실행 모델이다. 
서버리스 아키텍처는 인프라를 관리할 필요 없이 애플리케이션과 서비스를 구축하고 실행하는 방식이다.
서버리스 모델을 사용하면 개발자는 유휴 용량에 대한 비용을 지불하지 않는다. 비용 청구는 코드 실행을 시작하면 시작되고 실행을 멈추면 종료되고, 일반적으로 실행 시간 및 요구되는 리소스를 바탕으로 가격이 책정된다.

### 서버리스 서비스 유형
* functions / code execution (Lambda)
* APIs (API Gateway)
* Databases (Aurora DB, DynamoDB)
* Object storage (S3)
* orchestration (CloudWatch events, CICD with CodePipeline, CodeBuild, AI, SageMaker)
 
### 서버리스 장점
* 실제 사용량에 대해서만 비용이 청구되므로 경제적
* 인프라 관리가 아닌 코드 작성에 집중할 수 있어 개발자 생산성 향상
* 간단한 패키징 및 배포 

### 서버리스 단점
* 실행되는 함수가 호출되기 위해 컨테이너가 실행되는 대기 시간(Cold-Start)이 존재하기 때문인데 느리다. 빠른 응답이 필요한 제품의 경우 서버리스는 좋은 선택이 아닐 수 있다. 
    

Reference
* [서버리스란?](https://www.ibm.com/kr-ko/topics/serverless)
* [서버리스 컴퓨팅](https://www.samsungsds.com/kr/insights/1232763_4627.html)