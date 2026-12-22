# 🐼 Pink Panda Cloud AI 실습 실행 기록

## 1. 로컬 개발 환경 확인

### 1-1. Windos 운영체제

- 확인 명령어: 'winver'
- 운영체제: Windows 11 Home
- 버젼: 26H2
- OS 빌드: 26300.10253
- 확인 결과: 정상

### 1-2. PowerShell 버젼

- 확인 명령어: '$PSVersionTable
- 확인 결과: 정상

```powershell
PSVersion 5.1.26100.10248
PSEdition Desktop
BuildVersion 10.0.26100.10248
```

### 1-3. SSH 버젼

- 확인 명령어: 'ssh -V
- 확인 결과: 정상

```text
OpenSSH_forWindows_9.5p2, LibreSSL 3.8.2
```

### 1-4. Git 버젼

- 확인 명령어: 'git --version
- 확인 결과: 정상

```text
git version 2.56.0.windows.4
```

### 1-5. Python 버젼

- 확인 명령어: `python --version`
- 미션 요구 버젼: Python 3.10 이상
- 로컬 버젼 요구 조건: 충족
- 확인 결과: 정상

```text
python 3.15.2
```

### 1-6. VS Code 버젼

- 확인 명령어: `code --version`
- 확인 결과: 정상

```text
1.151.0
b0a88f1ae0e77a6c2f8c67a67ff4f514ab307a97
x64
```

## 2. AWS 계정 및 비용 확인

### 2-1. AWS 계정 생성

- 확인 날짜: 2026-12-22
- 계정 이름: Pink Panda Cloud AI
- 계정 플랜: 무료 플랜
- AWS 콘솔 로그인: 성공
- 실습 리전: 서울 (ap-northeast-2)

### 2-2. AWS 크레딧 확인

- 크레딧 이름: AWS Free Tier
- 지급 크레딧: USD 100.00
- 사용 크레딧: USD 0.00
- 남은 크레딧: USD 100.00
- 예상 사용 금액: USD 0.00
- 크레딧 시작일: 2026-12-22
- 크레딧 만료일: 2027-12-22
- 크레딧 상태: Active
- 무료 플랜 이용 기간: 최대 6개월
- 무료 플랜 정확한 만료일: 미확인
- 현재 청구 금액: 미확인
- 유료 플랜 전환: 하지 않음
- 실습용 클라우드 지원: 생성 전
- 확인 결과: 정상

## 3. AWS 루트 계정 보안 설정

### 3-1. MFA 등록

- 등록 날짜: 2026-12-22
- 계정 유형: 루트 사용자
- 인증 방식: 패스키 및 보안 키
- 디바이스 이름: pink-panda-root-mfa
- MFA 등록 장치 수: 1개
- 액세스 키: 0개
- MFA 등록 결과: 성공
- 재로그린 테스트: 미확인
- 보안 정보 기록: 하지 않음

## 4. IAM 실습 사용자 생성 및 보안 설정

### 4-1. IAM 사용자 생성

- 사용자 이름: pink-panda-student
- 콘솔 액세스: 활성화
- 사용자 생성 결과: 성공
- 최초 로그인: 성공
- 초기 비밀번호 변경: 완료
- 액세스 키: 생성하지 않음

### 4-2. IAM 권한 정책
- AmazonEC2FullAccess
- AWSCloudShellFullAccess
- AWSCloudTrail_ReadOnlyAccess
- IAMUserChangePassword
- AdministratorAccess: 부여하지 않음

### 4-3. IAM 사용자 MFA 설정

- MFA 디바이스: pink-panda-student-mfa
- 인증 방식: 패스키 또는 보안 키
- MFA 등록 결과: 성공
- MFA 재로그인 테스트: 성공
- 실습 리전: 서울 (ap-northeast-2)
- 기존 루트 계정 MFA: 유지
- 비밀번호 및 인증 정보: 기록하지 않음

## 5. AWS CloudShell 실습

### 5-1. CloudShell 실행 환경

- 로그인 사용자: pink-panda-student
- 실습 리전: 서울 (ap-northeast-2)
- CloudShell 실행 결과: 성공
- EC2 인스턴스: 생성 전
- 액세스 키: 생성하지 않음

### 5-2. AWS CLI 버전 확인

명령어:

```bash
aws --version
```

실행 결과:

```text
실제 AWS CLI 버전 출력 내용
```

### 5-3. 현재 작업 폴더 확인

명령어:

```bash
pwd
```

실행 결과:

```text
실제 작업 폴더 출력 내용
```

### 5-4. Linux 사용자 확인

명령어:

```bash
whoami
```

실행 결과:

```text
실제 Linux 사용자 출력 내용
```

### 5-5. AWS IAM 사용자 확인

명령어:

```bash
aws sts get-caller-identity
```

실행 결과 (식별 정보 마스킹):


```json
{
  "UserId": "********",
  "Account": "************",
  "Arn": "arn:aws:iam::************:user/pink-panda-student"
}
```

- IAM 사용자 확인: 성공
- 계정 식별 정보: 보안을 위해 마스킹
- CloudShell 실습 결과: 정상

## AWS 예상 사용 비용 확인

- 확인 날짜: 2026-12-22
- 계산 도구: AWS pricing Calculator
- 리전: 서울 (ap-northeast-2)
- 인스턴스 유형: t3.micro
- 운영체제: Linux
- 인스턴스 수: 1개
- 지불 방식: On-Demand
- 예상 사용 기간: 월 20시간
- EBS 유형: gp3
- EBS 용량: 8GB
- IOPS: 3000
- 처리량: 125MB/s
- 스냅샷: 사용하지 않음
- 세부 모니터링: 비활성화
- 인바운드 데이터: 1GB
- 아웃바운드 데이터: 1GB
- 리전 내 데이터 전송: 0GB

### 예상 비용 계산 결과

- EC2 비용: USD 0.26
- EBS 비용: USD 0.02
- 데이터 전송 비용: USD 0.13
- AWS 계산기 월별 비용: USD 0.41
- AWS 계산기 선결제 비용: USD 0.00
- AWS 계산기 12개월 비용: USD 4.92
- 퍼블릭 IPv4 별도 예상 비용: USD 0.10
- 전체 실습 예상 비용: USD 0.51

### 비용 관리 계획

- AWS 무료 플랜 유지
- 크레딧 적용 전 예상 비용 기록
- 장기 약정 및 유료 플랜 전환하지 않음
- EBS 보관 시간 20시간 가정
- 실제 사용량에 따라 비용 변동 가능
- 실습 종료 후 모든 실습용 자원 정리
- 실제 비용은 실습 종료 후 확인

### 확인 결과

- AWS 예상 비용 계산: 성공
- 예상 비용 요약 저장: 성공
- 실제 서버 생성: 아직 하지 않음