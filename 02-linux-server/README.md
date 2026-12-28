# 02. Linux Server Infrastructure

은행 업무 환경을 가정한 Windows 서버의 Linux 전환 및 인프라 서비스 구축 프로젝트

## 프로젝트 개요

기존 Windows 기반 서버 환경을 CentOS Stream 9 기반의 Linux 환경으로 전환하고, 기업 내부 업무에 필요한 네트워크 서비스를 구축한 프로젝트입니다.

EVE-NG 및 VMware 기반의 가상 인프라 환경에서 Linux 서버를 구성하고, FTP, Web, Intranet, Email, DNS 서비스를 구축했습니다.

특히 서버 운영체제 전환에 따른 서비스 연속성 확보, 운영비용 절감, 서버 접근 제어 및 보안성 강화를 주요 목표로 설정했습니다.

## 프로젝트 정보

| 구분 | 내용 |
| --- | --- |
| 프로젝트 유형 | 팀 프로젝트 |
| 수행 기간 | 2026.09.01 ~ 2026.09.04 |
| 수행 인원 | 4명 |
| 개인 역할 | 팀장 / FTP 및 Email 서버 구축 |
| 구축 환경 | On-Premises Virtual Infrastructure |
| 프로젝트 주제 | 은행 내부 Linux 서버 인프라 구축 |

## 사용 기술

### Infrastructure & Tools

| 구분 | 기술 |
| --- | --- |
| 네트워크 가상화 | EVE-NG Professional Edition |
| 서버 가상화 | VMware Workstation Pro |
| 서버 운영체제 | CentOS Stream 9 |
| 클라이언트 운영체제 | Windows 7 |
| 원격 접속 및 관리 | MobaXterm / SSH |

### Linux & System Administration

- Linux Package Management (YUM / RPM)
- Systemd / Systemctl
- Linux User Account Management
- Linux File & Directory Management
- SSH
- TCP / UDP
- Linux Firewall Management

### Server & Services

| 서비스 | 주요 기술 |
| --- | --- |
| FTP Server | vsftpd |
| Email Server | Sendmail / Dovecot |
| Web Server | Apache HTTP Server / httpd / mod_ssl |
| DNS Server | BIND |
| Intranet Server | Linux 기반 내부 웹 서비스 |

### Security

- iptables
- firewalld
- chroot
- User Access Control
- Root Account Access Restriction
- Service Port Management
- SMTP Banner Configuration

## 주요 수행 내용

### 1. Windows 서버의 Linux 전환

- 기존 Windows 서버 환경을 CentOS Stream 9 기반으로 전환
- Linux 서버 운영 환경 구성
- 서버별 IP 주소 및 네트워크 환경 설정
- Linux 기반 서버 패키지 설치 및 서비스 환경 구성

### 2. Linux 기반 인프라 서비스 구축

- FTP 서버를 통한 파일 전송 서비스 구성
- Web 서버를 통한 웹 서비스 제공
- Intranet 서버를 통한 내부 업무 서비스 구성
- Email 서버를 통한 메일 송·수신 환경 구성
- DNS 서버를 통한 도메인 이름 해석 환경 구성

### 3. 네트워크 및 서버 환경 구성

- 기업 내부 업무 환경을 가정한 네트워크 구성
- 부서 및 서버 용도에 따른 VLAN 및 IP 대역 확인
- 서버별 네트워크 연결 환경 구성
- SSH를 통한 원격 서버 관리

### 4. 서버 보안 및 접근 제어

- 서버별 서비스 포트 및 방화벽 정책 설정
- 사용자 계정별 접근 권한 구성
- 불필요한 접근 제한을 통한 서버 보안 강화
- 서비스별 접근 제어 및 정상 동작 확인

### 5. 서비스 동작 검증

- 서비스 데몬 활성화 및 실행 상태 확인
- TCP / UDP 포트 대기 상태 확인
- 클라이언트 기반 서비스 접속 테스트
- 사용자 권한 및 접근 제한 동작 확인
- 방화벽 적용 후 서비스 정상 동작 확인

## 개인 담당 업무

### 1. 프로젝트 팀장

프로젝트 팀장으로서 전체적인 프로젝트 일정과 서버 구축 진행 상황을 관리하고, 팀원별 담당 서비스의 구성 내용과 최종 수행 결과를 검토했습니다.

- 프로젝트 수행 일정 및 진행 상황 관리
- 팀원별 서버 구축 진행 상황 확인
- 담당 서비스별 기술적 구성 내용 검토
- 팀원 간 의견 조율 및 회의 진행
- 프로젝트 발표 자료 구성 및 내용 검토
- 최종 구축 결과 및 발표 자료 점검

### 2. Linux FTP 서버 구축

CentOS Stream 9 기반의 FTP 서버를 구축하고, 사용자 계정별 접근 권한 및 디렉토리 접근 제한 정책을 구성했습니다.

#### FTP 서비스 구성

- vsftpd 패키지 설치 및 설치 상태 확인
- FTP 관련 설정 파일 및 디렉토리 구조 확인
- FTP 서비스 데몬 활성화 및 시작
- 서비스 실행 상태 및 네트워크 포트 대기 상태 확인
- FTP 접속 배너 설정

#### 사용자 접근 제어

- chroot 기능을 활용한 사용자별 디렉토리 접근 제한
- 특정 사용자 계정의 chroot 예외 설정
- user_list 및 ftpusers 기반 접속 제한 설정
- root 계정의 FTP 접속 제한 확인
- 사용자 계정별 FTP 로그인 및 디렉토리 접근 테스트

#### FTP 서버 방화벽 구성

- iptables 패키지 설치 및 서비스 구성
- SSH 및 FTP 관련 서비스 포트 허용 정책 설정
- Loopback 인터페이스 통신 허용
- 기존 연결 및 관련 연결 패킷 허용
- 기본 INPUT 정책 DROP 설정
- 방화벽 적용 전·후 FTP 서비스 접속 확인

### 3. Linux Email 서버 구축

Sendmail과 Dovecot을 활용하여 Linux 기반 메일 송·수신 환경을 구성하고, 메일 서비스 관련 접근 제어 및 방화벽 정책을 설정했습니다.

#### Sendmail 기반 메일 전송 환경 구성

- Sendmail 패키지 설치 및 설치 상태 확인
- 메일 서비스 관련 설정 파일 및 디렉토리 구조 확인
- SMTP 기반 메일 전송 환경 구성
- 메일 서버 서비스 설정 및 실행 상태 확인
- SMTP 접속 메시지 및 서비스 배너 설정
- 메일 서버 정보 노출을 줄이기 위한 배너 설정 검토

#### Dovecot 기반 메일 수신 환경 구성

- Dovecot 패키지 설치 및 설치 상태 확인
- Dovecot 관련 설정 파일 및 디렉토리 구조 확인
- 사용자 인증 및 메일 수신 환경 구성
- 메일 송·수신 서비스 연동 환경 구성

#### Email 서버 방화벽 및 서비스 검증

- iptables 기반 메일 서비스 방화벽 정책 구성
- 메일 서비스 관련 네트워크 접근 제어
- 사용자 계정 간 메일 송·수신 테스트
- 방화벽 적용 후 정상적인 메일 송·수신 확인

## 주요 보안 적용 사항

| 보안 항목 | 적용 내용 |
| --- | --- |
| FTP 디렉토리 접근 제어 | chroot 기반 사용자별 접근 범위 제한 |
| FTP 계정 접근 제어 | user_list 및 ftpusers 기반 접속 제한 |
| 관리자 계정 보호 | root 계정의 FTP 접속 제한 |
| FTP 네트워크 접근 제어 | iptables 기반 서비스 포트 및 패킷 제어 |
| 기본 차단 정책 | FTP 서버 INPUT 기본 정책 DROP |
| 메일 서버 정보 노출 완화 | SMTP Greeting 메시지 및 배너 설정 |
| Email 네트워크 접근 제어 | iptables 기반 메일 서비스 접근 제어 |

## 프로젝트 주요 성과

- Windows 기반 서버의 Linux 환경 전환 및 서비스 구축 경험 확보
- CentOS Stream 9 기반 기업 내부 인프라 서비스 구성
- FTP, Web, Intranet, Email, DNS 서비스 구축 및 연동
- Linux 사용자 계정 및 서비스 접근 제어 구성
- iptables 기반 호스트 방화벽 정책 설정 경험 확보
- chroot 기반 FTP 디렉토리 접근 제한 구현
- Sendmail 및 Dovecot 기반 메일 송·수신 환경 구축
- 방화벽 적용 후 서비스 정상 동작 검증
- 팀장으로서 프로젝트 일정 관리 및 기술적 진행 상황 검토 경험 확보

## 프로젝트 상세 자료

[📄 프로젝트 발표 자료(PDF) 보기](./02-linux-server.pdf)

발표 자료에는 네트워크 설계도, IP 주소 구성, Linux 서버별 패키지 설치 및 설정 과정, 사용자 접근 제어, 방화벽 정책, 서비스별 동작 검증 결과가 포함되어 있습니다.

---

본 프로젝트에 사용된 기업명, 도메인, IP 주소 등은 실습을 위해 설정한 가상의 정보이며, 실제 기업 및 서비스와 관련이 없습니다.
