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

## 2026-12-18 · Wazuh → Discord 연동 원인 분석
**한 일**
- 공개 전 점검: 저장소 파일과 커밋 히스토리에서 웹훅 주소, 비밀번호, 개인키, 개인 이메일을 검색, 발견된 것 없음
- 매니저 컨테이너가 새 설정을 읽었는지 확인 (`ossec.conf`에 `<integration>` 반영, 재생성 후 `Up`)
- 재시작 후 공격을 다시 시뮬레이션해 규칙 5712(Level 10) 경보 생성 확인, `integrations.log`에서 Wazuh가 Discord 주소로 전송을 시도한 기록 확인
- 컨테이너 안에서 `curl`로 직접 보낸 테스트 메시지는 Discord에 도착(`HTTP 200`) → 네트워크와 웹훅은 정상
- `slack` 스크립트를 디버그 모드로 직접 실행해 Discord가 `HTTP 400`으로 거부하는 것 확인
- 메시지 형식을 바꿔 가며 비교해 원인 특정: `ts`(시각) 값이 문자열이면 `400`, 값을 없애거나 숫자로 보내면 `200`

**원인**
- Wazuh `slack.py` 185번 줄 `msg['ts'] = alert['id']`가 `"1797582887.135395"` 같은 **문자열**을 보내는데, Discord의 Slack 호환 주소는 이 형식을 거부함. 응답: `{"attachments": ["0"]}`

**조치와 상태 (12-18 시점)**
- 185번 줄을 `msg['ts'] = int(float(alert['id']))`로 수정한 파일을 컨테이너에 복사해 테스트하는 단계에서 작업 종료. 이 시점에는 수정 후 Discord 경보 도착을 확인하지 못했음

**문제와 해결**
- "경보가 생겼는데 알림이 없음" → 로그에서 전송 시도 확인 → `curl`로 구간 분리(네트워크 정상) → 스크립트 디버그 출력으로 `400` 확인 → 형식별 비교로 원인 필드 특정. 증상에서 시작해 구간을 나눠 좁혀 가는 방식으로 해결

## 2026-12-19 · Wazuh → Discord 연동 완료
**한 일**
- 노트북 재부팅 후 VM을 다시 켜서 컨테이너 상태 확인. 컨테이너 안의 `slack.py`가 원래 코드(`alert['id']`)로 돌아가 있음을 발견
- 수정한 `slack.py`를 `docker-compose.yml`로 마운트해 재생성했지만, 호스트 파일이 원래 코드로 덮어써져 있었음. 컨테이너가 시작할 때 기본 파일을 다시 쓰는 것으로 추정(덮어쓰는 지점은 직접 확인하지 못함)
- 기본 파일 대신 Wazuh의 **커스텀 연동** 방식으로 변경: `slack`, `slack.py`를 `custom-discord`, `custom-discord.py`로 복사하고 185번 줄 수정, 파일 2개를 `docker-compose.yml`에 마운트, 설정의 연동 이름을 `custom-discord`로 변경
- 매니저 컨테이너 재생성 후 SSH 무차별 대입을 재현 → 규칙 5712(Level 10) 경보가 Discord에 자동 도착, 공격을 한 번 더 실행해 반복 수신도 확인
- `docker-compose.yml.bak`은 `shred`로 삭제하고, 쓰지 않는 `slack.py`도 삭제
- VM을 재부팅한 뒤 공격을 다시 실행해 Discord 경보가 도착하는 것을 확인 (재시작 후에도 유지됨)
- 커스텀 연동 파일 2개와 Discord 경보 캡처를 저장소에 추가 (웹훅 주소 포함 여부 검사: 없음)
- README 정리: 맨 위에 문제·조치·확인 방법 요약표, Wazuh 섹션을 5-1~5-4로 분리, 한계 항목 추가
- 저장소 이미지 17장을 한 장씩 점검 (사용자명·이메일·웹훅·서버 목록 노출 없음, 메타데이터 없음) 후 저장소를 Public으로 전환

**문제와 해결**
- 기본 파일 수정이 재시작에서 유지되지 않음 → 기본 파일 이름을 피해 `custom-` 이름으로 바꿔 해결
- PowerShell에서 경로 끝 `\"` 때문에 `scp` 대상이 잘못 해석됨 → 끝의 `\` 제거
- 출력된 코드 줄을 명령어로 붙여넣어 `syntax error` 발생 → 명령어 블록만 복사

## 2026-12-21 · AI를 활용한 경보 분석
**한 일**
- 정상 활동과 공격이 섞인 경보를 만들었음 (존재하지 않는 계정 `intruder1~10`으로 SSH 로그인 시도, 키 인증 접속, `sudo`, 재부팅)
- `alerts.json`에서 필드를 한 줄씩 뽑아 AI에게 주고 공격 / 정상 / 오탐으로 분류하게 한 뒤, 내가 아는 정답과 대조
- 무차별 대입(5710·5712)은 공격, 실패 뒤 성공(40112)은 정상(내 키 접속)으로 판단 → 정답과 일치
- 규칙 510(rootcheck) 약 40건은 AI가 오탐을 의심하고 패키지 검증을 제안 → `dpkg -V rust-coreutils` 이상 없음, `ls`·`cat`·`date`가 같은 파일(inode 1398, 링크 116개)임을 확인해 오탐으로 확정
- 콘솔(`tty1`) 로그인 실패 1회는 처음에 원인을 알 수 없어 "판단 불가, 로컬 1회, 위험도 낮음"으로 기록했다가, 로그 시각(UTC 23:46)을 한국 시간(08:46)으로 환산한 뒤 내가 비밀번호를 한 번 틀린 것으로 확인 (본인 기억 기준)
- 분석 내용을 `docs/ai-log-analysis.md`와 README 6장으로 정리 (SSH 키 지문은 가려서 기록)

**문제와 해결**
- 이전 날짜의 경보가 `alerts.json`에 없음(Wazuh가 날마다 로그를 나눠 보관) → 분석용 데이터를 새로 만들어서 진행
- VM 터미널에 PowerShell 명령을 입력해 `command not found`와 호스트 키 질문이 나옴 → 질문에 `yes`를 입력하지 않고 취소, 실행할 터미널을 구분
- 분석 문서에 AI가 표시하지 않은 "확신 정도"를 적었던 것을 발견해서 삭제하고, 다음 요청문에 확신 정도를 적게 하는 항목을 추가

## 2026-12-21 (오후) · Zabbix 시각 확인, PSK 적용, Wazuh 비밀번호 변경 중단
**한 일**
- Wazuh를 중지하고 Zabbix를 켜서 CPU 부하로 알림을 발생시킴. 발생(16:25:24)과 해제(16:30:24, 5분)가 **한국 시간**으로 Discord에 도착하는 것을 확인 (Zabbix 시각 항목 완료)
- 켜자마자 `/etc/passwd has been changed`(Information) 알림이 옴 → 파일 수정 시각(12-15)과 계정 목록(`zabbix`, `wazuh`)을 확인해 오탐으로 판단. 원인은 Zabbix가 6일간 꺼져 있다가 처음 비교한 것으로 추정
- **Zabbix Agent PSK 적용**: 키를 `/etc/zabbix/agent.psk`(소유자 `zabbix`, 권한 600)에 만들고 Agent는 `TLSConnect=psk`, `TLSAccept=psk`로 설정, 웹 호스트의 Encryption 탭에 같은 키 등록 (키 값은 저장소에 올리지 않음)
- 적용 후 호스트 상태 ZBX 초록, 암호화 PSK 표시. 평문 접속을 시도하면 `zabbix_get`이 거절되고, Agent 로그에 `unencrypted connections are not allowed`가 남는 것을 확인
- 작업 전 VM 스냅샷 `Zabbix시각확인완료`, 작업 후 `Zabbix_PSK완료` 저장
- Wazuh `kibanaserver` 비밀번호 변경을 시작했으나 **미완료** (아래)

**문제와 상태 (Wazuh `kibanaserver`)**
- 인덱서 보안 설정은 `securityadmin`으로 반영해야 하는데, 처음엔 설정 폴더 경로(`opensearch-security`)와 인증서 경로(`config/certs`)를 잘못 지정해 실패
- 해시 반영은 성공했지만 대시보드 로그인이 안 되고, 인덱서 로그에 `Authentication finally failed for kibanaserver`가 반복됨
- 확인한 것: 예전 기본 비밀번호는 이미 막혔고, compose 값은 인덱서에서 401. 즉 해시와 compose의 비밀번호가 서로 다름
- 한 비밀번호로 해시와 compose를 동시에 만드는 스크립트로 다시 반영했는데도 401. 원인 추정: `internal_users.yml`은 파일 하나를 마운트한 구조인데 `sed -i`가 파일을 새로 만들어, 실행 중인 컨테이너가 옛 파일을 계속 보고 있음 (아직 확인하지 못함. 컨테이너 재생성 후 확인 예정)
- **현재 상태: 대시보드가 인덱서에 접속하지 못해 Wazuh 웹 화면이 열리지 않음.** 경보 수집과 Discord 알림은 매니저가 처리하므로 별개로 동작하는 것으로 보이나 확인하지 못함

## 2026-12-22 · Wazuh 내부 계정 비밀번호 변경 완료
**한 일**
- 어제 멈춘 `kibanaserver`를 마무리: 컨테이너를 `down` 후 `up`으로 다시 만들고, 컨테이너가 보는 `internal_users.yml`의 해시 앞부분이 호스트 파일과 같은지 확인 → `securityadmin`으로 반영 → compose 값으로 인증 200, 대시보드 오류 0건, 접속 확인
- 어제의 실패 원인으로 추정되는 것: `sed -i`로 파일을 바꾸면 새 파일이 만들어지는데, 단일 파일 마운트는 실행 중인 컨테이너가 옛 파일을 계속 본다. (재생성 후 해결된 것으로 간접 확인했고, 옛 파일을 직접 비교해 보지는 못함)
- `wazuh-wui`(API 계정): 현재 비밀번호로 토큰을 받아 `PUT /security/users/2`로 변경 → 새 비밀번호로 인증 확인 → `docker-compose.yml`(2곳)과 `wazuh.yml`을 같은 값으로 교체 → 컨테이너 재생성
- 검증: 옛 기본값 `401`, 대시보드 API 연결 정상, 에이전트 Active, 재생성 후 SSH 무차별 대입을 재현해 규칙 5712 경보가 Discord로 도착
- 백업 파일 4개를 `shred`로 삭제, `docker-compose.yml` 권한 `600` 확인, 스냅샷 `Wazuh비밀번호변경완료` 저장
- README에 4-1(PSK), 5-3a(내부 계정), 배운 점, 한계를 반영
- PSK 화면을 점검하다 호스트의 `Connections from host`에 `No encryption`이 함께 켜져 있는 것을 발견 → 해제 후 `PSK`만 남고 ZBX 초록인 것을 확인

**문제와 해결**
- sudo 비밀번호를 여러 번 틀려 `down/up` 등이 실행되지 않은 채 다음 단계로 넘어감 → 어떤 명령이 실제로 실행됐는지 출력으로 확인한 뒤 진행. (Wazuh 경보에도 로그인 실패가 남음)
- 해시를 만들 때와 compose에 넣을 때 비밀번호를 따로 입력해 불일치 → 입력을 한 번만 받아 두 파일에 같이 쓰는 방식으로 변경
- 비밀번호 입력은 화면에 보이지 않아 오타가 잦음 → 입력 두 번 확인과 형식 검사를 넣음
- 해시 값을 채팅에 붙여 넣음 → 비밀번호 자체는 아니고 내부 전용 계정이라 위험은 낮다고 판단. 이후에는 붙이지 않음

## 2026-12-23 · 웹 서비스 HTTPS 적용
**한 일**
- 자체 서명 인증서 생성(SAN `localhost`, `127.0.0.1`), nginx에 HTTPS 설정 추가, 이미지 `sec-lab-web:2.0` 빌드 후 `web-tls` 컨테이너를 `127.0.0.1:8081`, `127.0.0.1:8444`로 실행
- 검증: HTTP `301`, 인증서 지정 접속 `200`, TLSv1.3, TLS 1.1 거절, Windows PC에서 직접 접속은 시간 초과, 브라우저 터널 접속 확인
- 작업 전 Wazuh와 Zabbix를 중지(재부팅 후 둘 다 켜져 있었음)

**문제와 해결**
- VM 터미널에 출력 결과와 Windows 명령을 입력해 `command not found`가 남 → 실행할 터미널을 구분

## 2026-12-24 · 알림 조건과 파일 권한 개선
**한 일**
- Zabbix CPU 트리거를 `avg(1m)>70`에서 `min(5m)>70`으로 변경
- 검증: 2분 부하에는 알림 없음, 8분 부하에는 15:58:24 발생·16:01:24 해제
- `wazuh.yml` 권한을 `664` → `600`으로 변경. 먼저 파일 소유자와 대시보드 컨테이너 사용자가 같은 uid `1000`인지 확인. 변경 후 컨테이너 3개 Up, 권한 오류 0건, 로그인과 에이전트 Active 확인

## 남은 과제
- [x] 웹 서비스 HTTPS (자체 서명 인증서)
- [x] `wazuh.yml` 권한 `600`으로 변경 (평문 비밀번호는 남음)
- [x] Zabbix CPU 트리거에 지속 시간 조건 추가
- [x] Wazuh `kibanaserver`, `wazuh-wui` 비밀번호 변경
- [x] Zabbix 알림 시각(한국 시간) 확인
- [x] Zabbix Agent PSK
