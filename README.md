# 홈랩 보안 실습: 서버 하드닝 · 컨테이너 · 모니터링 · 침입 탐지

VMware에 Ubuntu 서버를 직접 구축하고, Docker · Kubernetes · Zabbix · Wazuh를 올렸습니다.
도구를 설치하는 데서 끝내지 않고, **문제를 직접 찾아 조치한 뒤 다시 공격하거나 접속해서 검증**한 기록입니다.

## 한눈에 보기

| 영역 | 발견한 문제 | 조치 | 확인 방법 |
|---|---|---|---|
| SSH | 기본값은 비밀번호 로그인 허용 | 키 인증만 허용, root 접속 차단 | 비밀번호·root 접속이 거부됨 |
| Docker | ufw에서 막은 포트가 외부에서 접속됨 | `127.0.0.1`로 바인딩 | 외부 접속 시간 초과 |
| Kubernetes | 허용한 적 없는 80 포트가 응답 | 기본 포함된 Traefik 비활성화 | 외부 접속 시간 초과 |
| Zabbix | Agent 연결 실패, 알림 시각이 UTC | 주소를 `172.30.0.1`로 변경, 시간대 설정 | CPU 경고 발생·해제 알림 수신 |
| Wazuh | 설치 후 서버 디스크 100% | 취약점 탐지 기능 비활성화 | 재시작 후 재발 없음 |
| Wazuh → Discord | 경보는 생기는데 알림이 오지 않음 | 시각 값을 숫자로 바꾼 커스텀 연동 | 공격을 재현하면 알림 수신 |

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
`kibanaserver`, `wazuh-wui`는 내부 연결용이고 `127.0.0.1`에만 열려 있어 이번에는 바꾸지 않았습니다.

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

## 배운 점

- 방화벽 규칙만 확인해서는 부족하고, **외부에서 직접 접속해 검증**해야 합니다.
- 기본 설치에 포함된 서비스(Traefik, Docker 포트 매핑)가 의도하지 않은 노출을 만듭니다.
- 설정한 뒤에는 정상 동작과 차단 동작을 모두 확인해야 합니다.
- 도구를 올리기 전에 디스크·메모리를 먼저 계산해야 합니다. 기능 하나가 디스크를 가득 채울 수 있습니다.
- 로그를 모으는 것으로 끝나지 않고, **공격을 직접 재현해서 경보가 뜨는지** 확인해야 탐지가 동작한다고 말할 수 있습니다.
- 알림이 오지 않을 때는 **경보 생성 → 전송 시도 → 네트워크 → 형식** 순으로 구간을 나누면 원인을 빨리 좁힐 수 있습니다. 도구끼리 "호환된다"는 설명도 실제로 보내 봐야 압니다.

## 한계와 다음 계획

**한계**
- 공격은 내 PC에서 만든 시뮬레이션(SSH 무차별 대입 한 종류)만 검증했습니다.
- 서버 한 대에 모든 도구를 올린 구성이라 네트워크 대역 분리(DMZ 등)는 다루지 않았습니다.
- 디스크 문제로 Wazuh 취약점 탐지는 꺼 두었습니다.
- Wazuh `kibanaserver`, `wazuh-wui`는 기본 비밀번호 그대로입니다 (`127.0.0.1`로만 접근 가능).
- Zabbix 알림 시각이 한국 시간으로 나오는지는 설정 후 다시 확인하지 못했습니다.

**다음 계획**
- [x] Wazuh를 이용한 침입 탐지 (SSH 무차별 대입)
- [x] Wazuh `admin` 기본 비밀번호 변경
- [x] Wazuh 경보를 Discord로 전달
- [ ] Wazuh `kibanaserver`, `wazuh-wui` 기본 비밀번호 변경
- [ ] AI를 활용한 로그 분석
- [ ] Zabbix Agent 통신에 PSK 암호화 적용
- [ ] 웹 서비스에 HTTPS 적용
