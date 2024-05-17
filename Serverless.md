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

***
   
### AWS Lambda
AWS Lambda는 서버리스 컴퓨팅 서비스로, 사용자가 서버를 프로비저닝하거나 관리할 필요 없이 코드를 실행할 수 있도록 해준다. Lambda 함수는 사용자가 작성한 코드를 실행하고, 필요한 리소스를 자동으로 할당하며, 실행 시간에 따라 과금된다. 이 서비스를 사용하면 애플리케이션의 일부 또는 전체를 클라우드에서 실행할 수 있어 관리 작업을 최소화하고 확장성과 유연성을 높일 수 있다.

#### Lambda 환경 변수 사용
환경 변수를 사용하면 코드를 업데이트하지 않고도 함수의 동작을 조정할 수 있다. 환경 변수는 함수의 버전별 구성에 저장되는 문자열 쌍이다. Lambda 런타임은 환경 변수를 코드에서 사용할 수 있게 하고, 함수 및 호출 요청에 대한 정보를 포함하는 추가 환경 변수를 설정한다.      
![image](https://github.com/low-hill/Knowledge/assets/6086626/b7bf5e10-c9f5-44e3-86fc-f6768bda0330)

참고: 보안을 높이기 위해 데이터베이스 자격 증명 및 API 키 또는 권한 부여 토큰과 같은 민감한 정보를 저장하기 위해 AWS Secrets Manager를 사용하는 것이 좋다. (자세한 내용은 AWS Secrets Manager로 시크릿 생성 및 관리를 참조)

환경 변수는 함수 호출 전에 평가되지 않는다. 정의한 모든 값은 문자열 그대로 취급되며 확장되지 않는다.


Reference
* [서버리스란?](https://www.ibm.com/kr-ko/topics/serverless)
* [서버리스 컴퓨팅](https://www.samsungsds.com/kr/insights/1232763_4627.html)
* [AWS-📚-람다Lambda-개념-원리](https://inpa.tistory.com/entry/AWS-%F0%9F%93%9A-%EB%9E%8C%EB%8B%A4Lambda-%EA%B0%9C%EB%85%90-%EC%9B%90%EB%A6%AC)
* [Using Lambda environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html)
* [Defining environment variables](https://wanago.io/2023/03/27/api-nestjs-aws-secret-manager/)