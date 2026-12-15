# 작업 일지

## 2026-12-08 · 서버 구축
**한 일**
- VMware Workstation Pro 설치, Ubuntu Server 26.04 가상머신 생성
- OpenSSH 설치, 첫 SSH 접속 때 호스트 키 지문 대조
- LVM 확장 (14GB → 28GB), 시스템 업데이트, ufw 설정

**문제와 해결**
- 디스크가 일부만 할당됨 → `lvextend`, `resize2fs`로 확장
- 지문 확인 명령 오타(`_if`) → `-lf`로 수정

## 2026-12-09 · SSH 하드닝, Docker
**한 일**
- ed25519 키 인증 설정, 비밀번호 로그인과 root 접속 차단 후 차단 확인
- Docker 설치, nginx 실행, Dockerfile로 이미지 빌드

**문제와 해결**
- ufw에서 허용하지 않은 8081 포트가 외부에 노출됨 → `127.0.0.1` 바인딩 후 차단 확인

## 2026-12-11 · Kubernetes, Zabbix
**한 일**
- VM 메모리 6GB로 변경, k3s 설치, Pod 3개 배포, 자가 복구 확인
- Docker Compose로 Zabbix 7.0 구축, Agent 연결, SSH 터널로 접속
- CPU 70% 초과 Trigger 생성, 부하를 주어 경고 발생과 해제 확인

**문제와 해결**
- Traefik 때문에 80 포트가 노출됨 → Traefik 비활성화 후 차단 확인
- Zabbix Agent 연결 실패 → 인터페이스 주소를 `172.30.0.1`로 변경

## 2026-12-12 · 알림, 보고서
**한 일**
- C 드라이브 용량 점검
- Discord 웹훅 알림 설정, 발생과 해제 알림 수신
- Zabbix 서버 컨테이너에 `TZ=Asia/Seoul` 추가
- README 보고서 작성, GitHub 업로드

**문제와 해결**
- 알림 시각이 UTC로 표시됨 → 시간대 설정 추가
- `origin` 주소 오류 → `git remote set-url`로 수정
- 개인 이메일 노출 차단(GH007) → GitHub `noreply` 주소 사용

## 2026-12-14~15 · Wazuh 침입 탐지
**한 일**
- 오래된 스냅샷(`K8s배포_Traefik차단완료`) 삭제로 C 드라이브 약 6GB 확보
- 설치 전에 k3s와 Zabbix를 중지하고, VM을 끈 상태로 `Wazuh설치전` 스냅샷 저장
- Wazuh 4.14.11(manager / indexer / dashboard)을 Docker Compose로 설치, 포트는 `127.0.0.1`로만 열기
- SSH 터널로 대시보드 접속, 서버에 Wazuh Agent 설치 → `sec-lab` Active 확인
- 존재하지 않는 계정 10개로 SSH 로그인을 시도해 규칙 5710 · 5712(무차별 대입) 탐지 확인
- VM을 끈 상태로 `Wazuh탐지완료` 스냅샷 저장

**문제와 해결**
- 서버 디스크 100%(27GB/28GB)로 Wazuh 중단 → 컨테이너가 쓴 10.7GB 확인, 컨테이너와 불필요한 이미지 삭제, 취약점 탐지 비활성화 후 11GB 확보. 재시작 후 재발 없음
- 대시보드 접속 실패(`Connection refused`) → 이전에 `docker compose stop`으로 멈춰 둔 것이 원인, `up -d`로 재시작
- 터미널에 이전 출력까지 붙여넣어 `command not found` 발생 → `$` 뒤의 명령만 입력하도록 수정

## 2026-12-15 · Wazuh 비밀번호 변경
**한 일**
- 로그아웃 후 무작위 20자리 비밀번호 생성, 해시를 만들어 `internal_users.yml`과 `docker-compose.yml`에 반영
- 컨테이너 재시작 후 `securityadmin.sh`로 적용 (`Done with success`)
- 새 비밀번호로 로그인 성공, 옛 기본 비밀번호는 거부되는 것 확인
- 임시 파일과 옛 설정 백업 삭제(`shred`), `docker-compose.yml` 권한 `600`

**문제와 해결**
- 공식 절차가 한 번에 한 계정만 허용 → `admin`만 변경, `kibanaserver`·`wazuh-wui`는 다음으로 미룸

## 2026-12-15 · Wazuh → Discord 연동 (진행 중)
**한 일**
- Discord 웹훅을 만들고, Wazuh의 Slack 연동 형식(웹훅 주소 끝에 `/slack`)으로 `<integration>` 설정 추가 (경보 Level 10 이상)
- 웹훅 주소는 서버의 설정 파일(`wazuh_manager.conf`, 권한 `600`)에만 두고, 채팅·저장소에는 남기지 않음
- 매니저 재시작 후 `wazuh-integratord` 실행 확인

**문제 (미해결)**
- 공격을 시뮬레이션했으나 Discord 알림이 오지 않음. 설정 반영 여부, `integrations.log`, Level 10 경보 생성 여부를 확인하는 중에 작업 종료

## 다음 할 일
- [ ] Wazuh → Discord 알림 원인 확인 (`integrations.log`, 컨테이너 내 `ossec.conf` 반영 여부, 재시작 후 공격 재현 여부)
- [ ] README를 내 말로 다듬기
- [ ] 시간대 설정 후 Zabbix 알림 시각 확인
- [ ] Wazuh `kibanaserver`, `wazuh-wui` 비밀번호 변경
- [ ] AI 로그 분석
- [ ] Docker Desktop 데이터 점검 (C 드라이브 공간)
