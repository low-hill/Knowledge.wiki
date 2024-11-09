# Docker 이미지의 최적화가 중요한 이유
Docker 이미지의 최적화가 중요한 이유는 공간 및 비용을 절약할 수 있기 때문입니다. Docker의 이미지가 커질수록 다음과 같은 비용이 발생합니다:

* 시간: 빌드 및 배포 cycle이 느려짐
* 비용: 저장소와 네트워크 대역폭 비용 증가
* 성능: 애플리케이션의 응답이 저하됨

***
# Docker 이미지 최적화 사례
과도하게 커진 Docker 이미지가 디스크 공간을 차지하고, 배포 속도를 느리게 만듭니다. 아래는 이미지 크기를 최대 99%까지 줄이며, 효율적인 Docker 운영을 실현할 수 있는 방법에 대해 살펴봅니다.

실제 사례: 1.2GB에서 8MB로 최적화된 Docker 이미지
이 기법의 효과를 보여주기 위해 실제 사례를 살펴보겠습니다. Python 기반 머신러닝 애플리케이션의 Docker 이미지 크기를 1.2GB에서 8MB로 줄인 사례입니다. 여기서는 다음과 같은 기법을 활용했습니다.

멀티 스테이지 빌드 (Multi-stage builds)
레이어 최적화 (Layer optimizations)
최소화된 베이스 이미지 (Minimal base images) 사용 (Scratch 포함)
고급 기법: Distroless 이미지
보안 최적화 (Security best practices)

***

* [Docker pros are shrinking images by 99%: The hidden techniques you can’t afford to miss](https://aws.plainenglish.io/docker-pros-are-shrinking-images-by-99-the-hidden-techniques-you-cant-afford-to-miss-a70ee26b4cbf)