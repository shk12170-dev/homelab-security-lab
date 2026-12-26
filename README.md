# 홈랩 보안 실습: 서버 하드닝 · 컨테이너 · 모니터링 · 침입 탐지

VMware에 Ubuntu 서버를 직접 구축하고, Docker · Kubernetes · Zabbix · Wazuh를 올렸습니다.
도구를 설치하는 데서 끝내지 않고, **문제를 직접 찾아 조치한 뒤 다시 공격하거나 접속해서 검증**한 기록입니다.

같은 환경을 만드는 순서는 [설치 가이드](docs/SETUP.md)에 정리했습니다(새 VM에서의 전체 재현은 검증 전).

## 한눈에 보기

| 영역 | 발견한 문제 | 조치 | 확인 방법 |
|---|---|---|---|
| SSH | 기본값은 비밀번호 로그인 허용 | 키 인증만 허용, root 접속 차단 | 비밀번호·root 접속이 거부됨 |
| Docker | ufw에서 막은 포트가 외부에서 접속됨 | `127.0.0.1`로 바인딩 | 외부 접속 시간 초과 |
| 웹 서비스 | HTTP 평문 통신 | 자체 서명 인증서로 HTTPS, TLS 1.2 이상만 허용 | TLS 1.3 접속, 1.1 거절 |
| Kubernetes | 허용한 적 없는 80 포트가 응답 | 기본 포함된 Traefik 비활성화 | 외부 접속 시간 초과 |
| Zabbix | Agent 연결 실패, 알림 시각이 UTC | 주소를 `172.30.0.1`로 변경, 시간대 설정 | CPU 경고 발생·해제 알림 수신 |
| Zabbix Agent | Agent와 서버가 암호화 없이 통신 | PSK(사전 공유 키) 암호화 적용 | 평문 접속은 거절, PSK 연결만 정상 |
| Wazuh | 설치 후 서버 디스크 100% | 취약점 탐지 기능 비활성화 | 재시작 후 재발 없음 |
| Wazuh 내부 계정 | `kibanaserver`, `wazuh-wui`가 공개된 기본 비밀번호 | 해시 교체(인덱서), API로 변경(`wazuh-wui`) | 기본값 거부, 대시보드·경보·Discord 정상 |
| Wazuh → Discord | 경보는 생기는데 알림이 오지 않음 | 시각 값을 숫자로 바꾼 커스텀 연동 | 공격을 재현하면 알림 수신 |
| AI 로그 분석 | 정상 명령(`ls` 등)이 "변조"로 약 40건 경보 | AI가 오탐 가능성을 제기, 패키지 검증 명령 제안 | `dpkg -V` 이상 없음, 명령 116개가 한 파일 |

## 구성

```
Windows 11 (호스트)
 └─ VMware Workstation (NAT)
     └─ Ubuntu 26.04 LTS 서버 (2 vCPU, 6GB)
         ├─ SSH (키 인증만 허용) + ufw
         ├─ Docker ── nginx 웹서버 컨테이너
         ├─ k3s (Kubernetes) ── Deployment (Pod 3개)
         ├─ Zabbix 7.0 (Docker Compose: server / web / PostgreSQL)
         │   └─ Zabbix Agent ── CPU 경고 → Discord 알림
         └─ Wazuh 4.14 (Docker Compose: manager / indexer / dashboard)
             └─ Wazuh Agent ── SSH 로그인 실패 등 로그 수집 → 경보 → Discord 알림
```

| 영역 | 사용 기술 |
|---|---|
| 서버 | Ubuntu Server, LVM, ufw, OpenSSH |
| 컨테이너 | Docker, Dockerfile, Docker Compose |
| 오케스트레이션 | k3s v1.37 |
| 모니터링 | Zabbix 7.0, Discord 웹훅 |
| 보안 이벤트 탐지 | Wazuh 4.14 (manager / indexer / dashboard / agent) |

> 서버 메모리가 6GB라서 Wazuh를 올린 뒤에는 k3s와 Zabbix를 중지해 두었습니다. 각 단계는 해당 시점에 검증을 마쳤습니다.

## 1. 서버 구축과 SSH 하드닝

- ufw로 SSH만 허용한 상태에서 시작
- 첫 접속 때 호스트 키 지문을 서버 콘솔의 값과 대조 (중간자 공격 예방)
- ed25519 키 인증을 설정하고 비밀번호 로그인과 root 접속을 차단 ([설정](configs/ssh/01-hardening.conf))
- LVM이 디스크 일부만 할당한 것을 확인하고 `lvextend`, `resize2fs`로 확장 (14GB → 28GB)

**검증:** 비밀번호 인증과 root 접속이 모두 거부됩니다.

![비밀번호 · root 접속 차단](images/01-ssh-denied.png)

## 2. Docker: 방화벽을 우회하는 포트 노출

nginx 컨테이너를 실행한 뒤, Dockerfile로 직접 이미지를 빌드했습니다.

| 단계 | 내용 |
|---|---|
| 발견 | ufw에서 8081을 허용하지 않았는데 외부에서 접속됨 |
| 원인 | Docker의 포트 매핑은 NAT/FORWARD 경로를 사용해 ufw의 INPUT 규칙이 적용되지 않음 |
| 조치 | 컨테이너를 `127.0.0.1:8081:80`으로 바인딩 |
| 검증 | 서버 내부 접속은 정상, 외부 접속은 시간 초과 |

| 조치 전 | 조치 후 |
|---|---|
| ![8081 노출](images/02-docker-8081-open.png) | ![8081 차단](images/03-docker-8081-blocked.png) |

### 2-1. 웹 서비스에 HTTPS 적용

[Dockerfile](configs/docker-web/Dockerfile) · [nginx 설정](configs/docker-web/default.conf)

HTTP로만 열려 있던 nginx 컨테이너에 TLS를 적용했습니다. 도메인이 없는 실습 환경이라 자체 서명 인증서를 사용했습니다.

1. `openssl`로 인증서를 생성 (SAN에 `localhost`, `127.0.0.1`), 개인 키 권한 `600`
2. HTTP 요청은 HTTPS로 `301` 전환, TLS 1.2·1.3만 허용, 서버 버전 숨김(`server_tokens off`)
3. 개인 키는 이미지에 넣지 않고 실행할 때 읽기 전용으로 마운트
4. `127.0.0.1:8081`, `127.0.0.1:8444`에만 바인딩

| 검증 | 결과 |
|---|---|
| HTTP 접속 | `301`로 HTTPS 주소 안내 |
| 내 인증서를 지정해 접속 | `200`, 인증서 검증 통과 |
| 협상된 버전 | TLSv1.3 |
| TLS 1.1 접속 시도 | 서버가 `protocol version` 경고로 거절 |
| 외부 PC에서 직접 접속 | 시간 초과 |

![HTTPS 검증](images/21-web-https-verify.png)

브라우저에서는 SSH 터널로 접속합니다. 자체 서명 인증서라 경고가 표시되는 것이 정상입니다.

![HTTPS 접속 화면](images/20-web-https.png)

## 3. Kubernetes: 자가 복구와 불필요한 서비스 제거

직접 만든 이미지를 k3s에 옮겨 Pod 3개로 배포했습니다 ([설정](configs/kubernetes/deployment.yaml)).
Pod 하나를 강제로 삭제하자 새 Pod가 자동으로 생성되어 3개가 유지되었습니다.

| 단계 | 내용 |
|---|---|
| 발견 | 허용한 적 없는 80 포트가 `404`로 응답 |
| 원인 | k3s에 기본 포함된 Traefik이 외부에 노출 |
| 조치 | 사용하지 않는 Traefik 비활성화 ([설정](configs/kubernetes/k3s-config.yaml)) |
| 검증 | 외부 접속 시간 초과 |

| 조치 전 | 조치 후 |
|---|---|
| ![80 포트 응답](images/04-traefik-before.png) | ![80 포트 차단](images/05-traefik-after.png) |

## 4. Zabbix: 감시 → 탐지 → 알림 → 해제

[Docker Compose 설정](configs/zabbix/compose.yaml)

- 관리 화면은 `127.0.0.1`에만 열고 SSH 터널로 접속
- Agent는 Zabbix 컨테이너 대역에서만 접속 허용 (`Server=` 설정 + ufw)
- DB 비밀번호는 무작위로 생성해 `.env`로 분리 (저장소에서 제외)

**문제 해결:** 처음에는 Agent 연결이 실패했습니다. 인터페이스의 `127.0.0.1`은
Zabbix 컨테이너 자신을 가리키므로, Docker 네트워크의 게이트웨이 주소 `172.30.0.1`로 바꿔 해결했습니다.

| 연결 전 | 연결 후 |
|---|---|
| ![Agent 미연결](images/06-zabbix-before.png) | ![Agent 연결](images/07-zabbix-agent-ok.png) |

**탐지 검증:** `avg(/Zabbix server/system.cpu.util,1m)>70` Trigger를 만들고 부하를 발생시켰습니다.

![CPU 경고 발생](images/08-cpu-problem.png)
![CPU 경고 해제](images/09-cpu-resolved.png)

**알림 검증:** Discord로 발생과 해제(4분) 알림을 수신했습니다.

![Discord 알림](images/10-discord-alert.png)

알림 본문의 시각이 UTC로 표시되어(실제와 9시간 차이) 서버 컨테이너에 `TZ=Asia/Seoul`을 추가했습니다.
사고 분석에서는 로그 시간이 일치해야 하기 때문입니다.

**시각 재확인:** 한참 뒤 서버를 다시 켜서 CPU 부하를 주었더니 발생(16:25:24)과 해제(16:30:24, 5분)가 한국 시간으로 도착했습니다.
같은 때 `/etc/passwd has been changed` 알림이 하나 더 왔는데, 파일 수정 시각(12-15)과 계정 목록을 확인해
이번 작업과 무관한 오탐으로 판단했습니다. 6일간 꺼져 있던 Zabbix가 켜지며 처음 비교한 것으로 추정합니다(확정은 못 했습니다).

### 4-0. 알림 조건 개선: 잠깐 튀는 부하는 제외

처음 만든 조건은 `avg(...,1m)>70`이라 1분 평균만 넘어도 알림이 왔습니다. Wazuh를 켤 때처럼 일시적인 부하에도 반복해서 울려,
`min(/Zabbix server/system.cpu.util,5m)>70`(5분 내내 70% 초과)로 바꿨습니다.

![바꾼 Trigger 조건](images/22-zabbix-trigger-5m.png)

| 시험 | 결과 |
|---|---|
| 2분 부하 | CPU 게이지는 올라갔지만 Problems와 Discord 알림 없음 |
| 8분 부하 | 15:58:24 발생, 16:01:24 해제 |

![알림 이력](images/23-zabbix-problem-history.png)

대신 실제 문제를 알게 되는 시점이 늦어집니다. 빨리 알아야 하는 항목에는 짧은 조건이 맞을 수 있습니다.

### 4-1. Agent 통신 암호화(PSK)

Zabbix 서버와 Agent가 평문으로 통신하고 있었습니다. 같은 서버 안이라도 키로 서로를 확인하도록 바꿨습니다.

1. `openssl rand -hex 32`로 키를 만들어 파일에 저장 (소유자 `zabbix`, 권한 `600`, 키 값은 저장소와 채팅에 남기지 않음)
2. Agent 설정에 `TLSConnect=psk`, `TLSAccept=psk`, `TLSPSKIdentity`, `TLSPSKFile` 추가
3. 웹의 호스트 설정(Encryption)에서 양방향(Connections to host, from host)을 모두 PSK로 지정하고 같은 키 등록. `No encryption`은 해제

![PSK 적용 후 호스트 상태](images/18-zabbix-psk-host.png)

**검증:** 웹 화면은 ZBX 초록과 PSK 표시로 정상입니다. 암호화 없이 `zabbix_get`으로 질의하면 거절되고,
Agent 로그에 `unencrypted connections are not allowed`가 남았습니다.

![평문 접속 거부 로그](images/19-zabbix-agent-unencrypted-denied.png)

처음 적용할 때는 `Connections from host`에 `No encryption`이 함께 켜져 있어 서버가 평문 수신을 허용하는 상태였습니다. 화면의 암호화 표시를 다시 보고 발견해 해제했습니다.

Agent 설정만 먼저 바꾸자 서버가 평문으로 계속 접속을 시도해 이 로그가 반복되었습니다. 호스트에 키를 등록하기 전 상태입니다.

## 5. Wazuh: 보안 이벤트 탐지

Zabbix가 서버의 **상태**(CPU 등)를 본다면, Wazuh는 **로그에서 공격 징후**를 찾습니다.
공식 Docker Compose(single-node, 4.14.11)로 manager / indexer / dashboard를 올렸습니다.

- 모든 포트를 `127.0.0.1`에만 열고, 대시보드는 SSH 터널(`-L 8443:127.0.0.1:443`)로 접속
- 같은 서버에 Wazuh Agent(서버와 같은 4.14.11)를 설치해 `127.0.0.1:1514`로 연결
- 디스크 문제로 취약점 탐지 기능은 껐습니다 (5-1 참고)

![Agent 연결 전](images/11-wazuh-dashboard-no-agent.png)
![Agent 연결 후 (Active)](images/12-wazuh-agent-active.png)

### 5-1. 문제 해결: 디스크 100%

설치 후 서버 디스크가 가득 차서(28GB 중 27GB 사용, 남은 공간 0) 대시보드 접속이 되지 않았습니다.

| 단계 | 내용 |
|---|---|
| 발견 | 서버 `df -h /`가 100%. 볼륨은 1.1GB뿐인데 `/var/lib/containerd`가 19GB |
| 원인 | `docker ps -s`로 보니 `wazuh.manager` 컨테이너 한 곳이 컨테이너 안쪽에 10.7GB를 기록. 기본으로 켜져 있는 취약점 탐지(CVE 데이터)가 원인으로 의심됨 |
| 조치 | `docker compose down`(볼륨은 유지)으로 컨테이너 삭제, 쓰고 끝난 이미지 삭제, 설정에서 취약점 탐지를 `no`로 변경 후 재시작 |
| 검증 | 사용량 27GB → 16GB(11GB 여유). 재시작 후 `wazuh.manager`의 쓰기 용량이 287kB로 유지됨 |

원인을 코드 수준에서 완전히 증명하지는 못했고, 설정을 끈 뒤 재발하지 않음을 확인한 상태입니다.

### 5-2. 탐지 검증: SSH 무차별 대입

내 PC에서 존재하지 않는 계정 10개(`hacker1`~`hacker10`)로 SSH 로그인을 시도했습니다.
비밀번호 로그인은 막아 두었으므로 모두 실패하는 것이 정상입니다.

![SSH 로그인 시도](images/13-ssh-attack-simulation.png)

서버 `auth.log`에 10건이 남았고, 출발지는 내 PC(`192.168.88.1`)로 기록되었습니다.

![auth.log](images/14-ssh-authlog.png)

Wazuh는 같은 시각에 규칙 **5710**(존재하지 않는 계정으로 로그인 시도)을 반복해서 탐지했고,
관리자 권한(`sudo`) 사용도 규칙 5402로 기록했습니다.

![Wazuh 이벤트](images/15-wazuh-events-5710.png)

짧은 시간에 실패가 반복되자 규칙 **5712**(`sshd: brute force trying to get access to the system`)로
묶어서 경보했고, 공격 출발지(`data.srcip`)와 대상 계정이 함께 기록되었습니다.

![무차별 대입 경보](images/16-wazuh-brute-force-5712.png)

대시보드는 한국 시간(16:11), 서버 로그는 UTC(07:11)로 표시되지만 같은 시각입니다.

### 5-3. 기본 비밀번호 변경

Wazuh Docker 구성은 `admin` 계정이 공개된 기본 비밀번호로 시작합니다.
포트를 `127.0.0.1`로만 열어 두었지만, 기본값을 그대로 두지 않기 위해 공식 절차로 바꿨습니다.

1. 서버에서 무작위 20자리 비밀번호를 만들어 비밀번호 관리자에 저장 (채팅·저장소에는 남기지 않음)
2. 해시를 생성해 `internal_users.yml`에 반영하고, `docker-compose.yml`의 인덱서 비밀번호를 교체
3. 컨테이너를 다시 올린 뒤 `securityadmin.sh`로 인덱서에 적용
4. 임시 파일과 옛 설정 백업은 `shred`로 삭제, `docker-compose.yml` 권한을 `600`으로 제한

**검증:** 새 비밀번호로 로그인되고, 옛 기본 비밀번호는 `Invalid username or password`로 거부됩니다.

### 5-3a. 내부 계정 비밀번호 변경 (`kibanaserver`, `wazuh-wui`)

처음에는 내부 연결용이고 `127.0.0.1`에만 열려 있어 남겨 두었다가, 기본값을 두지 않기 위해 이어서 바꿨습니다.
두 계정은 저장 위치가 달라 방법도 다릅니다.

| 계정 | 용도 | 변경 방법 |
|---|---|---|
| `kibanaserver` | 대시보드 → 인덱서 | 새 비밀번호의 해시를 `internal_users.yml`에 넣고 `securityadmin.sh`로 인덱서에 반영, `docker-compose.yml`의 `DASHBOARD_PASSWORD`도 같은 값으로 교체 |
| `wazuh-wui` | 대시보드 → Wazuh API | API(`PUT /security/users/{id}`)로 변경, `docker-compose.yml`(2곳)과 대시보드 `wazuh.yml`도 같은 값으로 교체 |

**겪은 문제:** `kibanaserver`를 바꾼 뒤 대시보드가 인덱서에 접속하지 못했습니다. 인덱서 로그에는
`Authentication finally failed for kibanaserver`가 반복되었습니다. 원인을 좁힌 과정은 이렇습니다.
- 옛 기본 비밀번호는 이미 막혀 있었고, compose에 넣은 비밀번호도 401 → 해시와 compose의 비밀번호가 서로 다름
- 한 번 입력한 비밀번호로 해시와 compose를 스크립트가 같이 쓰도록 바꿨는데도 401
- `internal_users.yml`은 파일 하나를 컨테이너에 마운트한 구조인데 `sed -i`는 파일을 새로 만들어 바꿔치기하므로, 실행 중인 컨테이너가 옛 파일을 보고 있었던 것으로 추정
- 컨테이너를 `down` 후 `up`으로 다시 만들자 마운트 파일이 호스트와 일치하고, 해시 반영 후 인증 200, 대시보드 오류 0건

**검증:** 새 비밀번호는 통하고 옛 기본값은 `401`로 막혔습니다. 대시보드가 새 비밀번호로 API에 연결되고
에이전트가 Active이며, 컨테이너를 다시 만든 뒤에도 SSH 무차별 대입 경보(규칙 5712)가 Discord로 도착했습니다.
작업 전 VM 스냅샷을 만들어 두었고, 백업 파일은 확인 후 `shred`로 삭제했습니다.

### 5-4. 경보를 Discord로 전달

Wazuh의 Slack 연동 형식(웹훅 주소 끝에 `/slack`)으로 설정하고 Level 10 이상 경보만 보내도록 했습니다.
웹훅 주소는 서버의 설정 파일(권한 `600`)에만 두었습니다.

처음에는 경보가 생성되는데도 Discord에 알림이 오지 않았습니다. 경보 생성부터 전송까지 구간을 나눠 확인했습니다.

| 확인한 것 | 결과 |
|---|---|
| 컨테이너가 새 설정을 읽었는가 | 정상 (`ossec.conf`에 반영) |
| Wazuh가 전송을 시도했는가 | 정상 (`integrations.log`에 기록) |
| 컨테이너에서 `curl`로 직접 전송 | `HTTP 200`, 메시지 도착 → 네트워크와 웹훅은 정상 |
| `slack` 스크립트를 디버그로 직접 실행 | Discord가 `HTTP 400`으로 거부 |
| 메시지 형식을 바꿔 가며 비교 | `ts`(시각)가 문자열이면 `400`, 숫자이거나 없으면 `200` |

**원인:** `slack.py`가 `msg['ts'] = alert['id']`로 시각 값을 `"1797582887.135395"` 같은 문자열로 보내는데,
Discord의 Slack 호환 주소는 이 형식을 거부합니다.

**해결:** 해당 줄을 `int(float(alert['id']))`로 바꿨습니다. 기본 `slack.py`를 고쳐서 마운트하는 방식은
컨테이너가 시작할 때 원본으로 되돌려져서(정확한 지점은 확인하지 못했습니다) 유지되지 않았습니다.
그래서 Wazuh의 커스텀 연동 방식(`custom-` 이름의 스크립트)으로 바꿨습니다.
파일은 [`configs/wazuh/`](configs/wazuh/)에 있고, `docker-compose.yml`에서 컨테이너에 마운트합니다.

**검증:** SSH 무차별 대입을 다시 시도하자 규칙 5712(Level 10) 경보가 Discord에 자동으로 도착했습니다.
컨테이너 재생성과 VM 재부팅 후에도 같은 결과였습니다.

![Discord 경보](images/17-wazuh-discord-alert.png)

## 6. AI를 활용한 경보 분석

Wazuh 경보 약 90줄(공격과 정상 활동이 섞인 것)을 AI(Claude)에게 보여 주고 **공격 / 정상 / 오탐**으로 분류하게 했습니다.
공격은 내가 직접 만들어서 정답을 알고 있으므로, AI의 판단이 맞았는지 대조할 수 있습니다.
상세한 방법, 로그 일부, 한계는 [`docs/ai-log-analysis.md`](docs/ai-log-analysis.md)에 있습니다.

| 경보 | AI 판단 | 실제 | 결과 |
|---|---|---|---|
| 5710 ×20, 5712 (무차별 대입) | 공격 | 공격 | 일치 |
| 40112 (실패 뒤 성공, Level 12) | 정상일 가능성 높음 | 정상 (내 키 접속) | 일치 |
| 510 rootcheck ×약 40 (`ls` 등 "변조") | 오탐 가능성, 검증 제안 | 오탐 | 검증 후 확정 |
| 콘솔 로그인 실패 1회 | 오타일 가능성 | 내 비밀번호 오타 (본인 확인) | 일치 |

**규칙 510:** AI가 "서버 시작 때마다 같은 목록이 반복되고, 대상이 기본 명령뿐"이라는 점을 들어 오탐을 의심했고,
패키지 검증을 제안했습니다. 직접 실행해서 확인했습니다.

- `dpkg -V rust-coreutils`: 출력 없음 (설치된 파일이 패키지 원본과 같음)
- `ls`, `cat`, `date`가 같은 파일(inode `1398`)이고 링크가 116개: 프로그램 하나에 명령 116개가 이름만 달리 붙은 구조

Ubuntu 26.04는 기본 명령을 Rust로 다시 만든 패키지로 제공하는데, 오래된 규칙이 파일 안의 문자열(`bash`, `/bin/sh`)로 "변조"를 판단하다 보니 잘못 반응한 것입니다.

**AI 판단의 한계:** 40112는 "내 키로 접속했다"는 정답을 알아서 맞았는지 확인할 수 있었습니다. 키가 탈취된 실제 공격이라면 같은 로그가 나올 수 있습니다.
콘솔 로그인 실패는 로그만으로 원인을 알 수 없어 처음에는 결론을 내지 않았습니다. 로그 시각이 UTC(23:46)라서 기억과 연결하지 못했고, 한국 시간(08:46)으로 환산한 뒤에야 내가 비밀번호를 한 번 틀린 것으로 확인했습니다. 이 확인은 로그가 아니라 내 기억에 근거합니다.
이 분석에서 AI는 판단을 대신하지 않았고, **검증 방법을 제안하고 사람이 실행해서 확정**하는 방식으로 썼습니다.

## 배운 점

- 파일 하나를 컨테이너에 마운트했다면 `sed -i`로 바꾼 뒤 컨테이너를 다시 만들어야 새 파일이 보입니다. 설정을 바꿨는데 반영되지 않을 때는 **컨테이너가 보는 파일과 호스트 파일이 같은지**부터 확인합니다.
- 방화벽 규칙만 확인해서는 부족하고, **외부에서 직접 접속해 검증**해야 합니다.
- 기본 설치에 포함된 서비스(Traefik, Docker 포트 매핑)가 의도하지 않은 노출을 만듭니다.
- 설정한 뒤에는 정상 동작과 차단 동작을 모두 확인해야 합니다.
- 도구를 올리기 전에 디스크·메모리를 먼저 계산해야 합니다. 기능 하나가 디스크를 가득 채울 수 있습니다.
- 로그를 모으는 것으로 끝나지 않고, **공격을 직접 재현해서 경보가 뜨는지** 확인해야 탐지가 동작한다고 말할 수 있습니다.
- 알림이 오지 않을 때는 **경보 생성 → 전송 시도 → 네트워크 → 형식** 순으로 구간을 나누면 원인을 빨리 좁힐 수 있습니다. 도구끼리 "호환된다"는 설명도 실제로 보내 봐야 압니다.
- 탐지 규칙은 오탐을 냅니다. 경보의 심각도만 믿지 않고, **의심스러운 경보는 근거를 확인**해야 합니다. AI는 그 확인 방법을 정하는 데 쓸모가 있었습니다.

## 한계와 다음 계획

**한계**
- 공격은 내 PC에서 만든 시뮬레이션(SSH 무차별 대입 한 종류)만 검증했습니다.
- 서버 한 대에 모든 도구를 올린 구성이라 네트워크 대역 분리(DMZ 등)는 다루지 않았습니다.
- 웹 HTTPS는 자체 서명 인증서라 브라우저가 신뢰하지 않습니다. HSTS는 설정하지 않았습니다.
- 디스크 문제로 Wazuh 취약점 탐지는 꺼 두었습니다.
- 대시보드 설정 파일(`wazuh.yml`)에 `wazuh-wui` 비밀번호가 평문으로 있습니다. 권한은 `664`에서 `600`으로 좁혔습니다(파일 소유자와 컨테이너 사용자가 같은 uid `1000`인 것을 확인한 뒤 변경, 대시보드 정상).
- AI 분석은 실습용 로그 약 90줄로만 해 봤고, 오탐을 줄이는 규칙 수정은 제안만 했습니다.

**다음 계획**
- [x] Wazuh를 이용한 침입 탐지 (SSH 무차별 대입)
- [x] Wazuh `admin` 기본 비밀번호 변경
- [x] Wazuh 경보를 Discord로 전달
- [x] Wazuh `kibanaserver`, `wazuh-wui` 기본 비밀번호 변경
- [x] AI를 활용한 로그 분석 (경보 분류와 오탐 검증)
- [x] Zabbix Agent 통신에 PSK 암호화 적용
- [x] 웹 서비스에 HTTPS 적용 (자체 서명)
