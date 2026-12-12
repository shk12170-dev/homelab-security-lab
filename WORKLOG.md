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

## 다음 할 일
- [ ] README를 내 말로 다듬기
- [ ] 시간대 설정 후 알림 시각 확인
- [ ] C 드라이브 공간 확보
- [ ] Wazuh 침입 탐지, AI 로그 분석
