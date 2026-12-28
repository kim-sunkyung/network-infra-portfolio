# 04. AWS Cloud Security Assessment & Veritas Security Solution

은행 본사 및 지사 AWS 클라우드 환경 정보시스템 보안 진단 및 Veritas 기반 정보보호 프로젝트

## 프로젝트 개요

이전 프로젝트에서 Terraform으로 구축한 AWS 본사(HQ) 및 지사(BO) 클라우드 인프라를 기반으로 네트워크 보안 정책을 적용하고, 웹 취약점 공격 및 방어 테스트를 수행한 프로젝트입니다.

AWS Security Group, Network ACL(NACL), AWS WAF를 활용하여 다계층 보안 환경을 구성하고, bWAPP 기반의 웹 공격 테스트를 통해 보안 정책 적용 전·후의 차이를 비교했습니다.

또한 AWS 보안 진단 체크리스트를 활용하여 계정, 리소스 및 운영 관리 영역을 점검하고, Veritas 기반 이메일 보안 환경에서 내부 정보 유출 시나리오를 구성하여 탐지 및 분석 과정을 수행했습니다.

## 프로젝트 정보

| 구분 | 내용 |
| --- | --- |
| 프로젝트 유형 | 팀 프로젝트 |
| 수행 기간 | 2026.12.01 ~ 2026.12.24 |
| 수행 인원 | 4명 |
| 개인 역할 | 팀장 / 본사 WAF / 계정 관리 보안 진단 / SQL Injection / 사내 이메일 보안 |
| 구축 환경 | AWS Cloud / Web Security Lab |
| 프로젝트 주제 | AWS 클라우드 환경 정보시스템 보안 진단 및 Veritas 보안 솔루션 |

## 사용 기술

### Cloud & Infrastructure

| 구분 | 기술 |
| --- | --- |
| Cloud Platform | AWS |
| Infrastructure as Code | Terraform |
| Network | VPC, Subnet, Route Table |
| Compute | EC2 |
| Load Balancing | Application Load Balancer(ALB) |
| Remote Access | SSH / PuTTY |

### Network & Web Security

- AWS Security Group
- AWS Network ACL(NACL)
- AWS WAF
- Web ACL
- AWS WAF Managed Rules
- AWS WAF Traffic Overview
- Web Attack Log Analysis
- bWAPP

### Vulnerability Assessment

- SQL Injection
- Cross-Site Scripting(XSS)
- OS Command Injection
- Path Traversal
- AWS Security Assessment Checklist
- IAM Account Management
- Password Policy
- MFA

### Enterprise Security Solution

- Veritas Enterprise Vault
- Merge1
- Active Directory
- Insight eDiscovery
- Email Archiving
- Email Content Analysis
- Information Leakage Investigation

## 주요 수행 내용

### 1. AWS 클라우드 보안 아키텍처 구성

- 기존 Terraform 기반 AWS 본사 및 지사 인프라 활용
- AWS Security Group 기반 인스턴스 수준 접근 제어
- Network ACL 기반 서브넷 수준 접근 제어
- AWS WAF 기반 웹 애플리케이션 보안 정책 적용
- Application Load Balancer와 Web ACL 연동
- 네트워크 및 웹 애플리케이션 다계층 보안 구성

### 2. AWS Security Group 및 Network ACL 구성

- 기존 Security Group 정책 검토
- 서비스별 허용 포트 및 접근 범위 확인
- 불필요한 네트워크 접근 제한
- Network ACL 인바운드 및 아웃바운드 정책 구성
- SSH, HTTP, HTTPS 등 서비스별 접근 정책 검토
- 본사 및 지사 네트워크 보안 정책 적용

### 3. AWS WAF 기반 웹 보안 환경 구축

- AWS WAF Web ACL 생성
- AWS Managed Rules 기반 웹 보안 정책 구성
- Web ACL과 Application Load Balancer 연동
- 웹 요청 허용 및 차단 정책 설정
- 웹 공격 트래픽 모니터링
- WAF 차단 결과 및 공격 로그 분석

### 4. 웹 취약점 공격 및 방어 테스트

bWAPP 기반의 은행 업무 웹 애플리케이션 환경에서 대표적인 웹 취약점을 대상으로 공격 및 방어 테스트를 수행했습니다.

| 테스트 항목 | 주요 내용 |
| --- | --- |
| SQL Injection | SQL 구문 삽입을 통한 데이터베이스 관련 취약점 검증 |
| XSS | 웹 입력값을 통한 스크립트 실행 취약점 검증 |
| OS Command Injection | 운영체제 명령어 처리 관련 취약점 검증 |
| Path Traversal | 비정상적인 파일 경로 접근 취약점 검증 |

#### 보안 정책 적용 전·후 비교

| 테스트 환경 | 목적 |
| --- | --- |
| WAF 미적용 + Low 모드 | 취약점 및 공격 성공 여부 확인 |
| WAF 미적용 + High 모드 | 애플리케이션 자체 보안 설정 효과 확인 |
| WAF 적용 + Low 모드 | WAF 기반 외부 공격 차단 효과 확인 |

- 웹 공격 유형별 테스트 수행
- 공격 성공 및 실패 결과 비교
- 애플리케이션 보안 설정 효과 확인
- WAF 보안 정책 적용 전·후 결과 비교
- WAF 차단 로그 및 요청 정보 확인

### 5. AWS 보안 진단

AWS 보안 진단 체크리스트를 기반으로 클라우드 환경의 보안 설정 및 관리 상태를 점검했습니다.

#### 계정 관리

- IAM 사용자 계정 식별 및 관리
- IAM 사용자 정보 및 태그 관리
- MFA 설정 여부 점검
- IAM 계정 패스워드 정책 점검
- 계정 접근 권한 및 관리 상태 확인

#### 리소스 관리

- Security Group 보안 정책 점검
- Network ACL 인바운드 및 아웃바운드 정책 확인
- Route Table 설정 점검
- AWS 주요 리소스 보안 설정 확인

#### 운영 관리

- 암호화 설정 관련 보안 점검
- 로깅 및 모니터링 설정 확인
- VPC Flow Logs 등 운영 관리 항목 검토
- 지속적인 보안 운영을 위한 설정 점검

### 6. Veritas 기반 사내 이메일 보안

기업 내부 중요 정보가 이메일을 통해 외부로 유출되는 상황을 가정하여 이메일 아카이빙 및 정보 유출 분석 환경을 구성했습니다.

- Active Directory 기반 사용자 및 도메인 환경 구성
- Enterprise Vault 기반 이메일 아카이빙 환경 구성
- Merge1 기반 이메일 및 문서 관련 보안 환경 구성
- Insight eDiscovery 기반 이메일 검색 및 분석 환경 구성
- 내부 중요 문서의 외부 이메일 전송 시나리오 구성
- 이메일 본문, 수신자 및 첨부파일 분석
- 숨은 참조(Bcc)를 활용한 정보 유출 시나리오 확인
- 아카이브 기반 이메일 추적 및 증거 확인

## 개인 담당 업무

### 1. 프로젝트 팀장

프로젝트 팀장으로서 전체 프로젝트 수행 일정과 보안 솔루션 구축 진행 상황을 관리하고, 각 담당 영역의 기술적 구성 및 테스트 결과를 검토했습니다.

클라우드 보안 구축, 웹 공격 및 방어 테스트, AWS 보안 진단, Veritas 솔루션 적용 과정이 프로젝트 목표에 맞게 연계될 수 있도록 전체 진행 상황을 확인했습니다.

- 프로젝트 수행 일정 및 진행 상황 관리
- 팀원별 담당 업무 및 구축 진행 상황 확인
- 본사 및 지사 보안 정책 구성 내용 검토
- 웹 공격 및 방어 테스트 결과 검토
- AWS 보안 진단 수행 내용 확인
- Veritas 보안 솔루션 적용 진행 상황 확인
- 팀원 간 기술적 의견 조율 및 회의 진행
- 최종 구축 결과 및 발표 자료 검토

### 2. 본사(HQ) AWS WAF 구축

본사 AWS 웹 서비스 환경을 대상으로 AWS WAF를 구성하고, Application Load Balancer와 연동하여 웹 애플리케이션 공격을 방어하는 환경을 구축했습니다.

#### Web ACL 생성 및 보안 정책 구성

- AWS WAF & Shield 콘솔 기반 Web ACL 생성
- 본사 웹 서비스에 적용할 WAF 보안 정책 구성
- AWS Managed Rules 기반 웹 공격 탐지 및 차단 환경 설정
- Web ACL 규칙 및 우선순위 확인
- 웹 요청에 대한 보안 정책 적용

#### Application Load Balancer 연동

- 본사 Application Load Balancer와 Web ACL 연결
- 보호 대상 AWS 리소스 확인
- 웹 요청에 대한 WAF 보안 검사 환경 구성
- 보안 정책 적용 전·후 서비스 동작 확인

#### WAF 모니터링 및 로그 분석

- AWS WAF Traffic Overview 확인
- 웹 요청 허용 및 차단 현황 확인
- 웹 공격 발생 및 차단 결과 모니터링
- 요청 정보 및 보안 규칙 적용 결과 분석
- 웹 공격 방어 효과 검증

### 3. SQL Injection 취약점 분석 및 방어 테스트

bWAPP 기반의 웹 애플리케이션을 활용하여 SQL Injection 취약점을 분석하고, 애플리케이션 자체 보안 설정 및 AWS WAF 적용에 따른 방어 효과를 비교했습니다.

#### 취약점 분석

- 웹 애플리케이션 SQL Injection 테스트 환경 확인
- 사용자 입력값과 SQL 처리 결과 간 관계 분석
- 보안 수준별 취약점 동작 차이 확인
- 웹 응답 메시지 및 처리 결과 분석

#### 공격 및 방어 테스트

- WAF 미적용 환경에서 SQL Injection 테스트
- Low 모드에서 공격 성공 여부 확인
- High 모드에서 애플리케이션 자체 방어 효과 확인
- WAF 적용 후 Low 모드에서 공격 차단 여부 확인
- 정상 요청과 비정상 요청 처리 결과 비교

#### 차단 결과 분석

- SQL Injection 공격 요청에 대한 응답 결과 확인
- 공격 성공 및 차단 결과 비교
- AWS WAF 보안 정책 적용 효과 검증
- WAF 로그 및 트래픽 모니터링 결과 확인
- 테스트 결과 정리 및 보안 개선 방향 검토

### 4. AWS 계정 관리 보안 진단

AWS 보안 진단 체크리스트를 기반으로 IAM 계정 관리 영역을 담당하여 계정 식별, 인증 및 패스워드 정책 관련 보안 설정을 점검했습니다.

#### IAM 사용자 계정 식별 관리

- IAM 사용자 계정 목록 및 관리 상태 확인
- 사용자별 식별 정보 관리 여부 점검
- 이름, 이메일, 부서 등 사용자 정보 태그 관리
- 계정 식별 및 관리 기준 확인

#### 계정 인증 및 접근 관리

- IAM 사용자 계정 인증 관련 설정 점검
- MFA 설정 및 적용 여부 확인
- 계정 접근 권한 관리 상태 검토
- 계정 관리 기준 준수 여부 확인

#### 패스워드 정책 점검

- IAM 계정 패스워드 정책 확인
- 패스워드 설정 기준 준수 여부 점검
- 계정 암호 정책 변경 사항 확인
- 계정 관리 관련 보안 취약 요소 검토

### 5. Veritas 기반 사내 이메일 정보 유출 탐지

기업 내부 중요 문서가 개인 이메일을 통해 외부로 유출되는 상황을 가정하고, 이메일 아카이빙 및 eDiscovery 환경을 활용하여 정보 유출 여부를 확인했습니다.

#### 정보 유출 시나리오 구성

- 사내 사용자 간 이메일 전송 시나리오 구성
- 회사 내부 중요 문서의 외부 전송 상황 가정
- 개인 이메일 및 숨은 참조(Bcc)를 활용한 전송 시나리오 구성
- 일반 이메일 화면에서 확인하기 어려운 숨은 수신자 정보 분석

#### 이메일 아카이브 분석

- Veritas 기반 이메일 아카이브 솔루션 접근
- Enterprise Vault에 저장된 이메일 정보 확인
- SMTP 형식의 이메일 속성 및 송·수신 정보 확인
- 보낸 사람 및 받는 사람 정보 확인
- 아카이브에 저장된 이메일 데이터 분석

#### Insight eDiscovery 기반 정보 유출 조사

- Merge1 서버의 Insight eDiscovery 환경 접근
- 기업 내부통제를 위한 조사 Case 생성
- Case Owner 및 아카이브 저장소 설정
- Analytics 기능 활성화
- 검색 조건 및 기간 설정
- 이메일 내용 및 첨부파일 검색

#### 이메일 및 첨부파일 분석

- 조사 대상 이메일 Review 화면 확인
- 숨은 참조(Bcc)로 전송된 외부 이메일 주소 확인
- 이메일 본문 및 수신자 정보 분석
- 첨부된 PDF 파일 내용 및 미리보기 확인
- 정보 유출 관련 이메일 및 첨부파일 확인
- 분석 결과 요약본 저장
- 이메일 아카이빙 기반 내부 정보 유출 추적 가능성 검증

## 주요 보안 적용 사항

| 보안 영역 | 적용 기술 및 점검 내용 |
| --- | --- |
| 네트워크 접근 제어 | AWS Security Group |
| 서브넷 접근 제어 | AWS Network ACL |
| 웹 애플리케이션 방어 | AWS WAF |
| 웹 공격 탐지 및 차단 | Web ACL / Managed Rules |
| 웹 공격 분석 | WAF Traffic Overview 및 차단 결과 확인 |
| 웹 취약점 검증 | bWAPP 기반 공격·방어 테스트 |
| 계정 보안 | AWS IAM |
| 인증 보안 | MFA 설정 점검 |
| 계정 관리 | IAM 사용자 식별 및 태그 관리 |
| 패스워드 보안 | IAM Password Policy |
| 이메일 데이터 보호 | Veritas Enterprise Vault |
| 정보 유출 분석 | Insight eDiscovery |
| 이메일 추적 | 이메일 본문, Bcc 및 첨부파일 분석 |

## 주요 테스트 결과

| 테스트 항목 | 검증 내용 |
| --- | --- |
| SQL Injection | 보안 수준 및 WAF 적용에 따른 공격 성공·차단 비교 |
| XSS | 웹 스크립트 실행 취약점 및 방어 효과 확인 |
| OS Command Injection | 운영체제 명령어 처리 취약점 및 방어 효과 확인 |
| Path Traversal | 비정상적인 파일 경로 접근 및 방어 효과 확인 |
| AWS WAF | 웹 공격 요청 차단 및 로그 확인 |
| AWS 계정 관리 | IAM 계정 식별 및 인증 정책 점검 |
| 사내 이메일 보안 | 외부 이메일을 통한 내부 문서 전송 시나리오 분석 |
| 정보 유출 추적 | 숨은 참조 및 첨부파일 확인 |

## 프로젝트 주요 성과

- 기존 Terraform 기반 AWS 인프라의 보안 환경 확장
- Security Group, NACL, WAF 기반 다계층 보안 구성
- AWS WAF와 Application Load Balancer 연동 경험 확보
- 웹 취약점 공격 및 방어 테스트 수행 경험 확보
- SQL Injection 공격 성공·차단 비교 분석
- 애플리케이션 자체 보안 설정과 WAF 방어 효과 비교
- WAF 기반 웹 공격 로그 및 차단 결과 분석
- AWS IAM 계정 관리 보안 진단 경험 확보
- AWS 계정 인증 및 패스워드 정책 점검
- Veritas 기반 이메일 아카이빙 및 정보 유출 분석 경험 확보
- Insight eDiscovery 기반 이메일 조사 및 증거 확인 경험 확보
- 숨은 참조(Bcc) 및 첨부파일 기반 정보 유출 추적
- 팀장으로서 프로젝트 일정 관리 및 기술적 진행 상황 검토 경험 확보

## 프로젝트 상세 자료

[📄 프로젝트 발표 자료(PDF) 보기](./04-aws-security-assessment.pdf)

발표 자료에는 AWS 보안 아키텍처, Security Group 및 NACL 구성, WAF Web ACL 생성 및 ALB 연동 과정, 웹 취약점 공격·방어 테스트, WAF 로그 분석, AWS 보안 진단 체크리스트, Veritas 솔루션 적용 및 이메일 정보 유출 분석 과정이 포함되어 있습니다.

---

본 프로젝트는 교육 및 보안 실습을 목적으로 구성한 가상의 은행 업무 환경에서 수행되었습니다. 실제 기업의 운영 시스템이나 데이터는 사용하지 않았습니다.
