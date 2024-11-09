# Docker 이미지의 최적화가 중요한 이유
Docker 이미지의 최적화가 중요한 이유는 공간 및 비용을 절약할 수 있기 때문입니다. Docker의 이미지가 커질수록 다음과 같은 비용이 발생합니다:

* 시간: 빌드 및 배포 cycle이 느려짐
* 비용: 저장소와 네트워크 대역폭 비용 증가
* 성능: 애플리케이션의 응답이 저하됨

***
# Docker 이미지 최적화
과도하게 커진 Docker 이미지가 디스크 공간을 차지하고, 배포 속도를 느리게 만듭니다. 아래는 이미지 크기를 최대 99%까지 줄이며, 효율적인 Docker 운영을 실현할 수 있는 방법에 대해 살펴봅니다.

1. 멀티 스테이지 빌드 (Multi-stage builds)
    * 여러 빌드 스테이지를 사용해 불필요한 빌드 파일을 최종 이미지에서 제외할 수 있습니다.
2. 레이어 최적화 (Layer optimizations)
    * RUN 명령을 최적화하고, 변경이 적은 레이어는 상단에 위치시켜 효율적인 캐싱을 유도합니다.
3. 최소화된 베이스 이미지 (Minimal base images) 사용 (Scratch 포함)
    * 최소한의 라이브러리만 포함된 이미지를 사용하여 필요한 요소만 포함하도록 합니다.
4. Distroless 이미지 사용
    *  운영체제 요소가 없는 최소 이미지를 사용하여, 보안성을 높이고 크기를 줄일 수 있습니다.
5. 보안 최적화 (Security best practices)

***

* [Docker pros are shrinking images by 99%: The hidden techniques you can’t afford to miss](https://aws.plainenglish.io/docker-pros-are-shrinking-images-by-99-the-hidden-techniques-you-cant-afford-to-miss-a70ee26b4cbf)
* https://dev.to/devops_descent/mastering-docker-essential-best-practices-for-efficiency-and-security-34ij?context=digest