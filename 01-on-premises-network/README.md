# 01. On-Premises Network Infrastructure

은행 업무 환경을 가정한 온프레미스 네트워크 및 Windows 서버 인프라 구축 프로젝트

## 프로젝트 개요

은행 내부 업무 환경을 가정하여 부서별 네트워크를 논리적으로 분리하고, 안정적인 네트워크 통신과 중앙 집중형 서버 서비스를 제공하는 온프레미스 인프라를 구축한 프로젝트입니다.

EVE-NG 기반의 네트워크 가상화 환경과 VMware 기반의 Windows 서버 환경을 연동하여 실제 기업 네트워크와 유사한 인프라를 구현했습니다.

VLAN을 통한 논리적 망 분리, EtherChannel을 활용한 대역폭 확장, PVST 및 HSRP 기반 이중화, NAT를 통한 내·외부 네트워크 연동을 주요 목표로 설정했습니다.

## 프로젝트 정보

| 구분 | 내용 |
| --- | --- |
| 프로젝트 유형 | 팀 프로젝트 |
| 수행 기간 | 2026.08.03 ~ 2026.08.07 |
| 수행 인원 | 4명 |
| 개인 역할 | 팀장 / 네트워크 및 Windows 서버 구축 |
| 구축 환경 | On-Premises Virtual Infrastructure |
| 프로젝트 주제 | 은행 내부 네트워크 및 Windows 인프라 서비스 구축 |

## 사용 기술

### Infrastructure & Tools

| 구분 | 기술 |
| --- | --- |
| 네트워크 가상화 | EVE-NG Professional Edition |
| 서버 가상화 | VMware Workstation Pro |
| 서버 운영체제 | Windows Server 2008, 2003 |
| 클라이언트 운영체제 | Windows 7 |

### Network

- VLAN
- Access / Trunk
- Inter-VLAN Routing
- EtherChannel
- PVST
- HSRP
- DHCP Relay Agent
- Static Routing
- Static / Dynamic NAT

### Server & Services

- DHCP Server
- FTP Server
- DNS Server
- Web Server
- Intranet Server
- Email Server
- IIS

## 주요 수행 내용

### 1. 네트워크 설계 및 구축

- 은행 내부 업무 환경을 가정한 네트워크 토폴로지 구성
- 부서 및 서버 용도에 따른 IP 대역 설계
- VLAN을 활용한 부서별 논리적 네트워크 분리
- Access 및 Trunk 설정을 통한 네트워크 연결
- Inter-VLAN Routing을 통한 VLAN 간 통신 구성

### 2. 네트워크 안정성 및 고가용성 구성

- EtherChannel을 활용한 링크 대역폭 확장
- PVST를 활용한 네트워크 루프 방지
- HSRP를 활용한 기본 게이트웨이 이중화
- 장애 테스트를 통한 이중화 동작 확인

### 3. 내부 및 외부 네트워크 연동

- 정적 기본 경로 설정
- Static / Dynamic NAT 구성
- 내부 IP 주소 보호 및 외부 네트워크 통신 구성
- DHCP Relay Agent를 활용한 타 네트워크 대역 IP 할당

### 4. Windows 기반 인프라 서비스 구축

- DHCP 서버를 통한 중앙 집중형 IP 주소 관리
- FTP 서버를 통한 파일 전송 서비스 구성
- DNS 서버를 통한 이름 해석 서비스 구성
- Web 및 Intranet 서버를 통한 내부 서비스 제공
- Email 서버 구성
- 네트워크와 서버 간 연동 및 통신 확인

## 개인 담당 업무

### 1. 프로젝트 팀장

프로젝트 팀장으로서 전체적인 진행 상황과 기술적 구성 내용을 확인하고, 네트워크 및 서버 구축 과정에서 각 담당 영역이 원활하게 연동될 수 있도록 관리했습니다.

- 프로젝트 수행 일정 및 진행 상황 관리
- 팀원별 담당 업무 진행 상황 확인
- 네트워크 및 서버 구축 내용 검토
- 담당 영역 간 설정 및 연동 사항 확인
- 팀원 간 의견 조율 및 회의 진행
- 최종 구축 결과 및 발표 자료 검토

### 2. 네트워크 장비 기본 설정

- 네트워크 장비 초기 설정 수행
- 네트워크 토폴로지에 따른 장비 기본 환경 구성
- 전체 네트워크 구축을 위한 기초 설정 작업 수행

### 3. Trunk 구성

- 스위치 간 Trunk 인터페이스 설정
- VLAN 트래픽 전달을 위한 네트워크 연결 구성
- Trunk 설정 상태 확인

### 4. EtherChannel 구성

- 물리적 링크를 논리적 링크로 통합
- 네트워크 대역폭 확장 및 링크 안정성 확보를 위한 EtherChannel 구성
- 인터페이스 및 EtherChannel 동작 상태 확인

### 5. Windows DHCP 서버 구축

- Windows Server 기반 DHCP 서버 역할 추가
- VLAN별 IP 주소 할당 범위(Scope) 구성
- 서브넷 마스크 및 기본 게이트웨이 설정
- 서버 및 네트워크 장비용 IP 주소 제외 범위 설정
- 중앙 집중형 IP 주소 할당 환경 구성

### 6. Windows FTP 서버 구축

- Windows Server 및 IIS 기반 FTP 서비스 구성
- FTP 사이트 추가 및 설정
- FTP 서비스 이용을 위한 사용자 계정 생성
- 사용자 기반 파일 전송 서비스 환경 구성

## 프로젝트 주요 성과

- 은행 업무 환경을 가정한 온프레미스 네트워크 인프라 구축
- VLAN 기반 부서별 논리적 망 분리 구성
- EtherChannel을 활용한 네트워크 대역폭 확장
- PVST 및 HSRP 기반 네트워크 안정성 및 고가용성 구성
- NAT를 활용한 내부 IP 보호 및 외부 네트워크 연동
- Windows 기반 중앙 집중형 인프라 서비스 구축
- 네트워크와 서버 간 통합 환경 구성 경험 확보
- 팀장으로서 프로젝트 일정 관리 및 기술적 진행 상황 검토 경험 확보

## 프로젝트 상세 자료

[📄 프로젝트 발표 자료(PDF) 보기](./01-on-premises-network.pdf)

발표 자료에는 네트워크 토폴로지, IP 주소 설계, 장비별 설정 과정, 네트워크 이중화 및 장애 테스트, Windows 서버 구축 과정이 포함되어 있습니다.

---

본 프로젝트에 사용된 기업명, 도메인, IP 주소 등은 실습을 위해 설정한 가상의 정보이며, 실제 기업 및 서비스와 관련이 없습니다.
