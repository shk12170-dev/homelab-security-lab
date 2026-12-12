# 홈랩 보안 실습: 서버 하드닝 · 컨테이너 · 모니터링

VMware에 Ubuntu 서버를 직접 구축하고, Docker · Kubernetes · Zabbix를 올리면서
**발견한 노출 문제를 조치하고 검증**한 기록입니다.

## 구성

```
Windows 11 (호스트)
 └─ VMware Workstation (NAT)
     └─ Ubuntu 26.04 LTS 서버 (2 vCPU, 6GB)
         ├─ SSH (키 인증만 허용) + ufw
         ├─ Docker ── nginx 웹서버 컨테이너
         ├─ k3s (Kubernetes) ── Deployment (Pod 3개)
         ├─ Zabbix 7.0 (Docker Compose: server / web / PostgreSQL)
         └─ Zabbix Agent ── CPU 경고 → Discord 알림
```

| 영역 | 사용 기술 |
|---|---|
| 서버 | Ubuntu Server, LVM, ufw, OpenSSH |
| 컨테이너 | Docker, Dockerfile, Docker Compose |
| 오케스트레이션 | k3s v1.37 |
| 모니터링 | Zabbix 7.0, Discord 웹훅 |

## 1. 서버 구축과 SSH 하드닝

- ufw로 SSH만 허용한 상태에서 시작
- 첫 접속 때 호스트 키 지문을 서버 콘솔의 값과 대조 (중간자 공격 예방)
- ed25519 키 인증 설정 후 비밀번호 로그인과 root 접속 차단 ([설정](configs/ssh/01-hardening.conf))
- LVM이 디스크 일부만 할당한 것을 확인하고 `lvextend`, `resize2fs`로 확장 (14GB → 28GB)

**검증:** 비밀번호 인증과 root 접속이 모두 거부됨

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

- Pod 하나를 강제로 삭제하자 새 Pod가 자동 생성되어 3개 유지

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
- DB 비밀번호는 무작위 생성해 `.env`로 분리 (저장소 제외)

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

## 배운 점

- 방화벽 규칙만 확인해서는 부족하고, **외부에서 직접 접속해 검증**해야 한다.
- 기본 설치에 포함된 서비스가 의도하지 않은 노출을 만들 수 있다.
- 설정한 뒤에는 정상 동작과 차단 동작을 모두 확인해야 한다.

## 한계와 다음 계획

- [ ] Zabbix Agent 통신에 PSK 암호화 적용
- [ ] 웹 서비스에 HTTPS 적용
- [ ] Wazuh를 이용한 침입 탐지
- [ ] AI를 활용한 로그 분석
