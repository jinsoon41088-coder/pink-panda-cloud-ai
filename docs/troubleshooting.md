# 🐼 Pink Panda Cloud AI 오류 해결 기록

## 1. 로컬 개발 환경 오류

### 1-1. PowerShell 명령어 입력 오류

- 오류 번호: 001
- 발생 단계: 실습 4단계
- 오류 상황: PowerShell 버전을 확인하는 과정에서 명령어 입력 오류 발생
- 잘못 입력한 명령어: `%PSVersinTable`
- 오류 메시지: `CommandNotFoundException`
- 오류 원인: $ 기호 대신 % 기호를 입력하고 Version을 Versin으로 잘못 입력함
- 해결 방법: 올바른 명령어 `$PSVersionTable` 입력
- 해결 단계: 실습 4-1단계
- 해결 결과: PowerShell 버전 정보 정상 출력
- 재발 방지 방법: 명령어를 실행하기 전에 기호와 영어 철자를 확인하기
- 해결 상태: 완료

### 1-2. 프로젝트 폴더 이동 오류

- 오류 번호: 002
- 발생 단계: 실습 12단계
- 오류 상황: cd 명령어를 사용하여 프로젝트 폴더로 이동하는 과정에서 오류 발생
- 잘못 입력한 명령어: `cd pink-panda-clound-ai`
- 오류 메시지: `ItemNotFoundException`, `PathNotFound`
- 오류 원인: cloud를 clound로 잘못 입력하여 존재하지 않는 폴더 경로를 지정함
- 해결 방법: 올바른 명령어 `cd pink-panda-cloud-ai` 입력
- 해결 단계: 실습 12-1단계
- 해결 결과: 프로젝트 폴더로 정상 이동
- 재발 방지 방법: 폴더 이름과 경로의 영어 철자를 정확하게 확인하기
- 해결 상태: 완료