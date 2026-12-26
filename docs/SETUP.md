# 설치 가이드: 다른 PC에서 같은 환경 만들기

> **주의:** 이 문서는 작업 기록을 바탕으로 정리한 것입니다. **새 VM에서 처음부터 끝까지 따라 해 검증하지는 않았습니다.**
> 버전이 달라지면 파일 위치나 줄 구성이 다를 수 있습니다. 막히면 각 도구의 공식 문서를 확인하세요.

`<VM_IP>`는 내 서버 주소(`ip a`로 확인), `ubuntu`는 서버 계정 이름입니다. 다르면 바꿔서 입력합니다.
비밀번호, PSK 키, 개인 키, 웹훅 주소는 저장소나 화면 캡처에 남기지 않습니다.

## 0. 준비

| 항목 | 사용한 값 |
|---|---|
| 가상화 | VMware Workstation, NAT |
| 서버 | Ubuntu Server 26.04 LTS, 2 vCPU, 메모리 6GB, 디스크 30GB 이상 |
| 메모리 제약 | Zabbix와 Wazuh를 동시에 켜지 않습니다. k3s도 Wazuh를 켤 때는 끕니다 |

단계마다 VM 스냅샷을 저장해 두면 되돌리기 쉽습니다.

## 1. 서버 기본 설정과 SSH

설치할 때 OpenSSH 서버를 선택합니다. 이후 서버에서 실행합니다.

```bash
sudo apt update && sudo apt upgrade -y
sudo ufw allow OpenSSH
sudo ufw enable
# LVM이 디스크 일부만 할당했다면 확장 (df -h / 로 먼저 확인)
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv && sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
git clone https://github.com/shk12170-dev/homelab-security-lab.git ~/lab
```

설정 파일은 Windows를 거치지 말고 **서버에서 바로 clone**합니다. Windows에서 받으면 줄바꿈(CRLF) 때문에 스크립트가 실행되지 않을 수 있습니다.

내 PC(PowerShell)에서 키를 만들고 공개 키를 등록합니다.

```powershell
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh ubuntu@<VM_IP> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

처음 접속할 때 표시되는 지문은 서버 콘솔의 `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` 값과 비교합니다.

**키로 접속되는 것을 확인한 뒤**, 접속 창을 하나 열어 둔 채 차단 설정을 적용합니다.

```bash
sudo cp ~/lab/configs/ssh/01-hardening.conf /etc/ssh/sshd_config.d/
sudo sshd -t && sudo systemctl restart ssh
```

## 2. Docker 웹 서버와 HTTPS

```bash
sudo apt install -y docker.io docker-compose-v2
cp -r ~/lab/configs/docker-web ~/web
mkdir -p ~/web/certs
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -keyout ~/web/certs/server.key -out ~/web/certs/server.crt -subj "/CN=sec-lab" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
chmod 600 ~/web/certs/server.key
sudo docker build -t sec-lab-web:2.0 ~/web
sudo docker run -d --name web-tls -p 127.0.0.1:8081:80 -p 127.0.0.1:8444:443 -v ~/web/certs:/etc/nginx/certs:ro sec-lab-web:2.0
```

확인:

```bash
curl -sI http://127.0.0.1:8081 | grep -iE '^HTTP|^Location'
curl -s -o /dev/null -w "%{http_code}\n" --cacert ~/web/certs/server.crt https://localhost:8444
```

`301`, `200`이 나와야 합니다. 브라우저 접속은 터널을 연 뒤 `http://localhost:8081`입니다.

```powershell
ssh -L 8081:127.0.0.1:8081 -L 8444:127.0.0.1:8444 ubuntu@<VM_IP>
```

## 3. Kubernetes (k3s)

```bash
sudo mkdir -p /etc/rancher/k3s
sudo cp ~/lab/configs/kubernetes/k3s-config.yaml /etc/rancher/k3s/config.yaml   # Traefik 끄기
curl -sfL https://get.k3s.io -o k3s-install.sh
less k3s-install.sh      # 내용을 확인한 뒤 실행
sudo sh k3s-install.sh
sudo ufw allow from 10.42.0.0/16 to any
sudo ufw allow from 10.43.0.0/16 to any
```

배포 파일은 HTTP만 쓰는 `sec-lab-web:1.0` 이미지를 사용합니다. 2장의 HTTPS 이미지(2.0)는 인증서가 필요해 여기에는 맞지 않으므로 따로 빌드합니다.

```bash
printf 'FROM nginx:alpine\nCOPY index.html /usr/share/nginx/html/index.html\n' | sudo docker build -t sec-lab-web:1.0 -f - ~/lab/configs/docker-web
sudo docker save sec-lab-web:1.0 | sudo k3s ctr images import -
sudo k3s kubectl apply -f ~/lab/configs/kubernetes/deployment.yaml
sudo k3s kubectl get pods
```

Pod 3개가 `Running`이면 정상입니다. Pod 하나를 `sudo k3s kubectl delete pod <이름>`으로 지우면 새로 생깁니다.

## 4. Zabbix

### 4-1. 서버 실행

```bash
cp -r ~/lab/configs/zabbix ~/zabbix && cd ~/zabbix
printf 'POSTGRES_PASSWORD=%s\n' "$(openssl rand -hex 16)" > .env && chmod 600 .env
sudo docker compose up -d
```

터널(`ssh -L 8090:127.0.0.1:8090 ubuntu@<VM_IP>`)을 열고 `http://localhost:8090`에 접속합니다.
처음 계정은 `Admin` / `zabbix`입니다. **로그인하면 바로 비밀번호를 바꿉니다.**

### 4-2. Agent 설치

```bash
sudo apt install -y zabbix-agent
sudo sed -i 's|^Server=.*|Server=172.30.0.0/16|' /etc/zabbix/zabbix_agentd.conf
sudo systemctl restart zabbix-agent
sudo ufw allow from 172.30.0.0/16 to any port 10050 proto tcp
```

웹에서 **Data collection → Hosts → Zabbix server**의 인터페이스 IP를 `172.30.0.1`, 포트 `10050`으로 바꿉니다. 잠시 뒤 `ZBX`가 초록색이 되어야 합니다.

### 4-3. 트리거와 Discord 알림 (웹에서 설정)

1. 호스트의 **Triggers → Create trigger**
   - 이름 `CPU 사용률 70% 초과`, Severity `High`
   - 조건식 `min(/Zabbix server/system.cpu.util,5m)>70`
2. **Administration → Macros**: `{$ZABBIX.URL}` = `http://localhost:8090`
3. **Alerts → Media types → Discord**: `Enabled`
4. 사용자(`Admin`)의 **Media**에 Discord를 추가하고 `Send to`에 Discord 웹훅 주소 입력
5. **Alerts → Actions → Trigger actions**: `Report problems to Zabbix administrators`를 `Enabled`

확인(8분 부하, 약 5분 뒤 알림):

```bash
timeout 480 sh -c 'for i in 1 2; do (while :; do :; done) & done; wait'
```

### 4-4. Agent 통신 암호화(PSK)

```bash
sudo sh -c 'openssl rand -hex 32 > /etc/zabbix/agent.psk'
sudo chown zabbix:zabbix /etc/zabbix/agent.psk && sudo chmod 600 /etc/zabbix/agent.psk
sudo tee -a /etc/zabbix/zabbix_agentd.conf >/dev/null <<'EOF'
TLSConnect=psk
TLSAccept=psk
TLSPSKIdentity=sec-lab-psk
TLSPSKFile=/etc/zabbix/agent.psk
EOF
sudo systemctl restart zabbix-agent
```

웹의 호스트 **Encryption** 탭에서 *Connections to host*와 *from host*를 **모두 PSK**로 하고 `No encryption`은 해제합니다.
Identity는 `sec-lab-psk`, PSK는 `sudo cat /etc/zabbix/agent.psk`의 값입니다. 입력한 뒤 터미널은 `clear`합니다.

## 5. Wazuh

먼저 다른 서비스를 끕니다.

```bash
cd ~/zabbix && sudo docker compose stop
sudo systemctl disable --now k3s && sudo /usr/local/bin/k3s-killall.sh
```

### 5-1. 설치

```bash
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-wazuh.conf && sudo sysctl --system
git clone --depth 1 -b v4.14.11 https://github.com/wazuh/wazuh-docker.git ~/wazuh-docker
cd ~/wazuh-docker/single-node
sudo docker compose -f generate-indexer-certs.yml run --rm generator
```

`docker compose up` 전에 두 가지를 바꿉니다.

- `docker-compose.yml`: 모든 `ports` 항목 앞에 `127.0.0.1:`을 붙입니다 (예: `"127.0.0.1:443:5601"`).
- 취약점 탐지 끄기 (디스크가 가득 차는 것을 막기 위함):

```bash
sed -i '/<vulnerability-detection>/,/<\/vulnerability-detection>/ s/<enabled>yes<\/enabled>/<enabled>no<\/enabled>/' config/wazuh_cluster/wazuh_manager.conf
sudo docker compose up -d
```

### 5-2. Agent 설치 (서버 자신)

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt-get update
sudo WAZUH_MANAGER="127.0.0.1" WAZUH_AGENT_NAME="sec-lab" apt-get install -y wazuh-agent=4.14.11-1
sudo systemctl enable --now wazuh-agent
```

대시보드는 `ssh -L 8443:127.0.0.1:443 ubuntu@<VM_IP>` 터널을 열고 `https://localhost:8443`으로 접속합니다.

### 5-3. 기본 비밀번호 3개 바꾸기

바꾸기 전에 스냅샷을 저장합니다. 비밀번호는 영문 대소문자, 숫자, `-`를 섞어 만듭니다.
**해시와 설정 파일에 같은 비밀번호를 넣어야** 합니다.

해시 만들기(비밀번호를 물어봅니다):

```bash
sudo docker run --rm -it wazuh/wazuh-indexer:4.14.11 bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/hash.sh
```

| 계정 | 해시를 넣는 곳 (`config/wazuh_indexer/internal_users.yml`) | 비밀번호를 넣는 곳 |
|---|---|---|
| `admin` | `admin:`의 `hash` | `docker-compose.yml`의 `INDEXER_PASSWORD` (모든 곳) |
| `kibanaserver` | `kibanaserver:`의 `hash` | `docker-compose.yml`의 `DASHBOARD_PASSWORD` |

파일을 고친 뒤에는 **컨테이너를 다시 만들어야** 새 파일이 보입니다. 그다음 인덱서에 반영합니다.

```bash
sudo docker compose down && sudo docker compose up -d
# 2~3분 기다린 뒤
sudo docker exec single-node-wazuh.indexer-1 bash -c 'export JAVA_HOME=/usr/share/wazuh-indexer/jdk; I=/usr/share/wazuh-indexer; C=$I/config/certs; bash $I/plugins/opensearch-security/tools/securityadmin.sh -f $I/config/opensearch-security/internal_users.yml -t internalusers -nhnv -cacert $C/root-ca.pem -cert $C/admin.pem -key $C/admin-key.pem -p 9200 -icl'
```

`Done with success`가 나와야 합니다.

`wazuh-wui`는 API로 바꿉니다. `<현재 비밀번호>`는 `docker-compose.yml`의 `API_PASSWORD` 값입니다.

```bash
read -rsp "현재 비밀번호: " O; echo; read -rsp "새 비밀번호: " N; echo
T=$(curl -sk -u "wazuh-wui:$O" -X POST "https://127.0.0.1:55000/security/user/authenticate?raw=true")
curl -sk -H "Authorization: Bearer $T" "https://127.0.0.1:55000/security/users?search=wazuh-wui"   # id 확인 (보통 2)
curl -sk -X PUT "https://127.0.0.1:55000/security/users/2" -H "Authorization: Bearer $T" -H "Content-Type: application/json" -d "{\"password\":\"$N\"}"
unset O N T
```

같은 새 비밀번호를 `docker-compose.yml`의 `API_PASSWORD`(2곳)와 `config/wazuh_dashboard/wazuh.yml`의 `password`에 넣고 `down`, `up -d`를 합니다.

마지막으로 비밀번호가 들어 있는 파일의 권한을 좁힙니다.

```bash
chmod 600 docker-compose.yml config/wazuh_dashboard/wazuh.yml
```

`wazuh.yml`은 파일 소유자의 uid가 대시보드 컨테이너 사용자(`1000`)와 같아야 합니다. `id -u`로 확인합니다.

### 5-4. 경보를 Discord로 보내기

```bash
cd ~/wazuh-docker/single-node
sudo cp ~/lab/configs/wazuh/custom-discord ~/lab/configs/wazuh/custom-discord.py .
sudo chmod 755 custom-discord custom-discord.py
```

`docker-compose.yml`의 `wazuh.manager` → `volumes`에 두 줄을 추가합니다.

```yaml
      - ./custom-discord:/var/ossec/integrations/custom-discord
      - ./custom-discord.py:/var/ossec/integrations/custom-discord.py
```

`config/wazuh_cluster/wazuh_manager.conf`의 `<ossec_config>` 안에 추가합니다. 웹훅 주소 **끝에 `/slack`**을 붙입니다.

```xml
  <integration>
    <name>custom-discord</name>
    <hook_url>Discord_웹훅_주소/slack</hook_url>
    <level>10</level>
    <alert_format>json</alert_format>
  </integration>
```

```bash
sudo docker compose down && sudo docker compose up -d
```

### 5-5. 탐지 확인

내 PC에서 없는 계정으로 10번 로그인을 시도합니다. 모두 실패하는 것이 정상입니다.

```powershell
1..10 | ForEach-Object { ssh -o BatchMode=yes -o PreferredAuthentications=password -o ConnectTimeout=5 attacker$_@<VM_IP> 2>&1 | Out-Null }
```

1분쯤 뒤 대시보드에 규칙 5710·5712가 보이고, Discord에 경보(Level 10)가 와야 합니다.

## 저장소에 없는 것

비밀번호, `.env`, PSK 키, TLS 개인 키, Discord 웹훅 주소, VM 이미지는 넣지 않았습니다. 위 순서대로 각자 새로 만듭니다.
