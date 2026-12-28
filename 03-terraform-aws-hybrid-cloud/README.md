# 03. Terraform-Based AWS Hybrid Cloud Infrastructure

은행 본사 및 지사 업무 환경을 가정한 Terraform 기반 AWS 하이브리드 클라우드 인프라 구축 프로젝트

## 프로젝트 개요

은행 본사(HQ)와 지사(BO)의 업무 환경을 가정하여 AWS 기반 클라우드 인프라를 구축하고, Terraform을 활용해 주요 인프라 자원을 코드로 관리한 프로젝트입니다.

본사와 지사별 독립적인 AWS 네트워크 환경을 구성하고, VPC Peering을 통한 네트워크 연계 및 Route 53, CloudFront 기반 도메인·웹 서비스 접근 환경을 구축했습니다.

기존 온프레미스 업무 환경에서 클라우드 기반 인프라로의 확장을 고려하고, IaC를 활용한 인프라 구축 자동화와 운영 효율성 향상을 주요 목표로 설정했습니다.

## 프로젝트 정보

| 구분 | 내용 |
| --- | --- |
| 프로젝트 유형 | 팀 프로젝트 |
| 수행 기간 | 2026.11.03 ~ 2026.11.30 |
| 수행 인원 | 4명 |
| 개인 역할 | 팀장 / 본사 AWS 인프라 구축 / Terraform / Route 53 / CloudFront |
| 구축 환경 | AWS Cloud / IaC |
| 프로젝트 주제 | 은행 본사 및 지사 AWS 하이브리드 클라우드 환경 구축 |

## 사용 기술

### Infrastructure & Tools

| 구분 | 기술 |
| --- | --- |
| Cloud Platform | AWS |
| Infrastructure as Code | Terraform v1.12.2 |
| Infrastructure Automation | AWS CloudFormation |
| Server OS | Amazon Linux 2 |
| Code Editor | Sublime Text |
| Script | Shell Script |
| Remote Access | SSH / PuTTY |

### AWS Services

| 구분 | 기술 |
| --- | --- |
| Network | VPC, Subnet, Route Table, Internet Gateway, NAT Gateway, VPC Peering |
| Compute | EC2, Auto Scaling |
| Load Balancing | Application Load Balancer(ALB), Target Group |
| Database | RDS |
| DNS | Route 53 |
| CDN | CloudFront |
| Monitoring | CloudWatch |
| Container | ECR, ECS, EKS |

### IaC & Configuration

- Terraform
- HCL
- AWS Provider
- Resource Dependency Management
- User Data
- Shell Script
- YAML
- CloudFormation Template

## 주요 수행 내용

### 1. AWS 하이브리드 클라우드 아키텍처 설계

- 은행 본사(HQ) 및 지사(BO) 업무 환경을 가정한 AWS 아키텍처 설계
- 본사 및 지사별 독립적인 VPC 구성
- Public / Private Subnet 기반 네트워크 분리
- 가용 영역(AZ)을 고려한 인프라 구성
- 외부 웹 서비스 및 내부 인트라넷 서비스 분리
- 본사 및 지사 네트워크 연계 구조 설계

### 2. Terraform 기반 인프라 구축

- Terraform을 활용한 AWS 인프라 자원 코드화
- VPC 및 Subnet 구성
- Internet Gateway 및 NAT Gateway 구성
- Route Table 및 네트워크 연결 설정
- Security Group 기반 네트워크 접근 제어
- EC2 인스턴스 및 Load Balancer 구성
- Terraform 실행을 통한 인프라 생성 및 동작 확인
- 인프라 코드 수정 및 재검증

### 3. AWS 컴퓨팅 및 서비스 환경 구축

- EC2 기반 웹 서버 및 인트라넷 서버 환경 구성
- Application Load Balancer 기반 트래픽 분산
- Auto Scaling 기반 인스턴스 확장 환경 구성
- RDS 기반 데이터베이스 환경 구성
- CloudWatch 기반 인프라 모니터링 환경 구성
- Public / Private 서비스 접근 경로 분리

### 4. 본사 및 지사 네트워크 연계

- VPC Peering을 통한 본사·지사 네트워크 연계
- 상호 VPC 통신을 위한 Route Table 설정
- 본사에서 지사 네트워크로의 통신 테스트
- 지사에서 본사 네트워크로의 통신 테스트
- 내부 네트워크 서비스 연동 환경 확인

### 5. DNS 및 콘텐츠 전달 환경 구축

- Route 53 기반 도메인 관리
- 도메인 및 서브도메인 레코드 구성
- CloudFront 기반 웹 서비스 접근 환경 구성
- 본사 및 지사별 서비스 Origin 구성
- 경로 기반 요청 처리 환경 구성
- CloudFront Functions를 활용한 URI 재작성
- HTTPS 기반 웹 서비스 접속 테스트

### 6. 컨테이너 기반 서비스 환경 구축

- ECR 기반 컨테이너 이미지 관리 환경 구성
- ECS 기반 컨테이너 서비스 구성
- EKS 기반 Kubernetes 클러스터 환경 구성
- CloudFormation 기반 컨테이너 인프라 구성
- 컨테이너 서비스 배포 및 접근 테스트

### 7. 인프라 동작 검증

- Terraform 코드 실행 및 리소스 생성 확인
- AWS Management Console 기반 리소스 구성 상태 확인
- EC2 및 Load Balancer 동작 상태 확인
- Auto Scaling Scale-Out 테스트
- 본사·지사 네트워크 통신 확인
- 도메인 기반 웹 서비스 접속 테스트
- HTTPS 기반 서비스 정상 동작 확인

## 개인 담당 업무

### 1. 프로젝트 팀장

프로젝트 팀장으로서 전체적인 프로젝트 진행 상황을 관리하고, 본사와 지사의 AWS 인프라 구성 및 Terraform 코드 작성 내용을 확인했습니다.

각 담당 영역의 구축 과정과 상호 연동 관계를 검토하여 프로젝트 전체 구조가 일관되게 구성될 수 있도록 관리했습니다.

- 프로젝트 수행 일정 및 진행 상황 관리
- 팀원별 담당 업무 진행 상황 확인
- 본사 및 지사 AWS 인프라 구축 내용 검토
- Terraform 코드 작성 진행 상황 확인
- 네트워크 및 서비스 간 연동 사항 검토
- 팀원 간 의견 조율 및 회의 진행
- 최종 구축 결과 및 발표 자료 검토

### 2. 본사(HQ) Terraform 기반 네트워크 인프라 구축

본사 AWS 환경의 주요 네트워크 인프라를 Terraform 코드로 구성하고, AWS Management Console을 통해 실제 생성된 리소스의 상태를 확인했습니다.

#### 담당 파일

| 파일 | 담당 내용 |
| --- | --- |
| `main.tf` | 본사 AWS 주요 인프라 및 네트워크 자원 구성 |
| `alb.tf` | Public / Private ALB 및 Target Group 구성 |
| `script.sh` | EC2 서버 초기 구성 및 서비스 설정 스크립트 |

#### VPC 및 네트워크 구성

- Terraform AWS Provider 기반 인프라 자원 정의
- 본사 VPC 생성
- Public / Private Subnet 구성
- 가용 영역(AZ)별 네트워크 배치
- Internet Gateway 구성
- NAT Gateway 및 Elastic IP 구성
- Public / Private Route Table 구성
- Subnet과 Route Table 연결
- 인터넷 및 내부 네트워크 트래픽 경로 구성
- Security Group 기반 접근 제어 설정
- AWS 콘솔에서 VPC 및 네트워크 자원 생성 상태 확인

### 3. 본사(HQ) EC2 서버 환경 구성

- Terraform 기반 EC2 관련 인프라 자원 구성
- Shell Script 기반 서버 초기 설정 환경 구성
- EC2 User Data를 활용한 서버 설정 자동화
- 본사 웹 서버 및 인트라넷 서버 환경 구성
- EC2 인스턴스의 네트워크 및 보안 그룹 설정 확인
- AWS Management Console 기반 인스턴스 생성 상태 확인

### 4. 본사(HQ) Application Load Balancer 구축

외부 웹 서비스와 내부 인트라넷 서비스의 접근 경로를 분리하기 위해 Public ALB와 Private ALB를 구성했습니다.

#### Public ALB

- 인터넷 접근형 Application Load Balancer 구성
- Public Subnet 기반 ALB 배치
- Public Target Group 구성
- HTTP Listener 설정
- 웹 서버 대상 트래픽 전달 환경 구성
- ALB와 Security Group 연동
- AWS 콘솔에서 로드밸런서 및 대상 그룹 상태 확인

#### Private ALB

- 내부 접근형 Application Load Balancer 구성
- Private Subnet 기반 ALB 배치
- Private Target Group 구성
- 인트라넷 서버 대상 트래픽 전달 환경 구성
- 내부 서비스 접근 경로 분리
- AWS 콘솔에서 로드밸런서 구성 상태 확인

### 5. 본사 및 지사 Route 53 기반 DNS 환경 구축

- Route 53 기반 도메인 관리 환경 구성
- 본사 및 지사 웹 서비스용 DNS 레코드 구성
- 루트 도메인 및 서브도메인 레코드 설정
- CloudFront 배포 대상 Alias 레코드 구성
- 웹 서비스 및 인트라넷 서비스별 도메인 접근 환경 구성
- DNS 레코드와 AWS 서비스 간 연동 상태 확인

### 6. 본사 및 지사 CloudFront 기반 서비스 접근 환경 구축

CloudFront를 활용하여 본사와 지사의 웹 서비스 및 인트라넷 서비스에 대한 도메인 기반 접근 환경을 구성했습니다.

#### 본사 CloudFront 구성

- 본사 웹 서비스용 CloudFront 배포 구성
- 본사 인트라넷 서비스용 CloudFront 배포 구성
- Public / Private ALB 기반 Origin 구성
- 도메인 및 CloudFront 배포 연동
- HTTPS 기반 웹 서비스 접속 테스트

#### 지사 CloudFront 구성

- 지사 웹 서비스 및 인트라넷 서비스 Origin 구성
- 본사 CloudFront 배포에서 지사 서비스 접근 경로 구성
- 경로 기반 요청 처리 환경 구성
- CloudFront Functions를 활용한 URI 재작성
- `/us` 경로 기반 지사 서비스 접근 환경 구성
- HTTPS 기반 지사 웹 서비스 접속 테스트

### 7. AWS Management Console 기반 인프라 검증

- 본사 VPC 생성 및 구성 상태 확인
- Subnet, Route Table, Gateway 설정 확인
- EC2 인스턴스 생성 및 네트워크 설정 확인
- Public / Private ALB 생성 상태 확인
- Target Group 구성 및 대상 상태 확인
- Route 53 DNS 레코드 설정 확인
- CloudFront 배포 및 Origin 설정 확인
- 도메인 기반 웹 서비스 정상 접속 확인

## 주요 인프라 설계 사항

| 설계 항목 | 적용 내용 |
| --- | --- |
| 인프라 자동화 | Terraform 기반 AWS 리소스 코드화 |
| 네트워크 분리 | Public / Private Subnet 기반 네트워크 구성 |
| 인터넷 연결 | Internet Gateway 기반 외부 네트워크 연결 |
| Private 네트워크 외부 통신 | NAT Gateway 기반 아웃바운드 통신 |
| 접근 제어 | Security Group 기반 네트워크 접근 제어 |
| 트래픽 분산 | Application Load Balancer 기반 트래픽 전달 |
| 서비스 분리 | Public ALB / Private ALB 기반 접근 경로 분리 |
| 본사·지사 연계 | VPC Peering 및 Route Table 기반 네트워크 연계 |
| 도메인 관리 | Route 53 기반 DNS 구성 |
| 콘텐츠 전달 | CloudFront 기반 서비스 접근 환경 구성 |
| 요청 경로 처리 | CloudFront Functions 기반 URI 재작성 |
| 서버 초기 구성 | Shell Script 및 EC2 User Data 활용 |

## 프로젝트 주요 성과

- Terraform 기반 AWS 인프라 구축 및 코드화 경험 확보
- 본사 및 지사별 독립적인 AWS 네트워크 환경 구축
- Public / Private Subnet 기반 네트워크 분리 구성
- Internet Gateway 및 NAT Gateway 기반 네트워크 환경 구성
- Public / Private ALB 기반 서비스 접근 경로 분리
- VPC Peering 기반 본사·지사 네트워크 연계
- Route 53 기반 도메인 관리 환경 구축
- CloudFront 기반 본사·지사 서비스 접근 환경 구성
- CloudFront Functions 기반 경로 처리 및 URI 재작성 경험 확보
- EC2 User Data 및 Shell Script 기반 서버 초기 구성 자동화
- Auto Scaling, RDS, CloudWatch 기반 클라우드 운영 환경 구성
- ECR, ECS, EKS 기반 컨테이너 인프라 구축 경험 확보
- AWS Management Console 기반 인프라 검증 경험 확보
- 팀장으로서 프로젝트 일정 관리 및 기술적 진행 상황 검토 경험 확보

## 프로젝트 상세 자료

[📄 프로젝트 발표 자료(PDF) 보기](./03-terraform-aws-hybrid-cloud.pdf)

발표 자료에는 AWS 하이브리드 클라우드 환경 구성도, 본사 및 지사 Terraform 코드, AWS 리소스별 구축 과정, 네트워크 연계 설정, Route 53 및 CloudFront 구성, ECR·ECS·EKS 구축 과정과 서비스 동작 검증 결과가 포함되어 있습니다.

---

본 프로젝트에 사용된 기업명, 도메인, IP 주소 등은 실습을 위해 설정한 가상의 정보이며, 실제 기업 및 서비스와 관련이 없습니다.
