## 개요

AWS 기반 웹 서비스를 Kubernetes(EKS)로 컨테이너 오케스트레이션하도록 변경한 참조 아키텍처다. 정적 콘텐츠는 CloudFront와 S3로 제공하고, 동적 요청은 ALB를 거쳐 EKS 워크로드로 전달한다.

## 아키텍처 도식

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[(S3 정적 콘텐츠 버킷)]
    ECR[(Amazon ECR)]
    Secrets[Secrets Manager]
    CW[CloudWatch]

    User -->|DNS 조회| Route53
    User -->|정적 콘텐츠 요청| CloudFront
    CloudFront -->|정적 파일 원본 조회| S3
    User -->|HTTPS 동적 요청| ALB

    subgraph AWS["AWS 계정"]
        subgraph VPC["VPC"]
            direction LR

            subgraph PublicSubnets["퍼블릭 서브넷 · 다중 AZ"]
                ALB[Application Load Balancer]
                NAT[NAT Gateway]
            end

            subgraph PrivateSubnets["프라이빗 서브넷 · 다중 AZ"]
                direction TB

                subgraph EKS["Amazon EKS 클러스터"]
                    direction TB
                    ControlPlane["EKS 관리형 컨트롤 플레인"]
                    Ingress["AWS Load Balancer Controller"]
                    Service["Kubernetes Service"]
                    subgraph Workloads["Managed Node Group · 워커 노드"]
                        direction LR
                        PodA["Pod A · 애플리케이션"]
                        PodB["Pod B · 애플리케이션"]
                        PodC["Pod C · 애플리케이션"]
                    end
                    HPA["Horizontal Pod Autoscaler"]
                    Ingress --> Service
                    Service --> PodA
                    Service --> PodB
                    Service --> PodC
                    HPA -.->|Pod 수 자동 조정| Workloads
                end

                DB[(Amazon RDS · Multi-AZ)]
            end
        end
    end

    ECR -->|이미지 Pull| Workloads
    ALB -->|Ingress 규칙에 따라 라우팅| Ingress
    PodA -->|읽기·쓰기| DB
    PodB -->|읽기·쓰기| DB
    PodC -->|읽기·쓰기| DB
    Workloads -->|비밀 정보 조회| Secrets
    Workloads -->|로그·메트릭 전송| CW
    Workloads -->|외부 통신| NAT
```

## 구성 및 책임

- **Route 53**: 서비스 도메인의 DNS 조회를 처리한다.
- **CloudFront + S3**: 정적 콘텐츠를 CDN으로 배포한다.
- **ALB + AWS Load Balancer Controller**: Kubernetes Ingress 리소스를 기반으로 외부 HTTPS 요청을 EKS 워크로드에 전달한다.
- **Amazon EKS**: Kubernetes 컨트롤 플레인을 관리형으로 제공한다.
- **Managed Node Group**: 프라이빗 서브넷의 워커 노드에서 애플리케이션 Pod를 실행한다.
- **Deployment / Service / HPA**: Pod 배포·복제본 관리, 내부 서비스 디스커버리, 부하에 따른 Pod 수평 확장을 담당한다.
- **Amazon ECR**: 컨테이너 이미지를 저장하고 워커 노드가 이미지를 가져온다.
- **Secrets Manager**: 애플리케이션의 민감 정보를 중앙 관리한다.
- **Amazon RDS Multi-AZ**: 프라이빗 데이터베이스 서브넷에서 관계형 데이터베이스의 고가용성을 제공한다.
- **CloudWatch**: 애플리케이션 및 인프라 로그·메트릭을 수집한다.
- **NAT Gateway**: 프라이빗 워커 노드의 필요한 아웃바운드 통신을 지원한다.

> 이 도식은 논리적 참조 구조다. 실제 배포 시에는 ALB와 NAT Gateway를 AZ별로 배치하고, EKS 노드 및 RDS 서브넷도 여러 AZ에 분산하는 구성을 권장한다.