# RMT INSTALL

Documentation: https://documentation.suse.com/sles/16.1/html/SLES-rmt-installing-configuring/
---

## 1. Installer le RMT 

```bash
zypper in rmt-server ansible-rmt-server
zypper patch

cd /usr/share/ansible/rmt
cp group_vars/all.yml.example group_vars/all.yml
vi group_vars/all.yml      # rmt_db_username, rmt_db_password, rmt: RMT_ORGANIZATION_USERNAME / RMT_ORGANIZATION_PASSWORD
                           # identifiants = SCC > Mirroring credentials 
ansible-playbook site.yml  

setsebool -P httpd_can_network_connect 1      # sinon 502
firewall-cmd --permanent --add-service={http,https} && firewall-cmd --reload
systemctl enable --now rmt-server-sync.timer rmt-server-mirror.timer

curl -s http://localhost/api/health/status    # {"state":"online"}
```
---

## 2. Refaire la CA et le certificat 

Le playbook génère une CA **sans nom ni `CA:TRUE`** et un certificat serveur **sans CN/SAN**. Les nœuds refusent les deux (`x509: certificate signed by unknown authority`). Re-signer uniquement le certificat serveur ne suffit pas : **il faut recréer la CA**.

```bash
sudo -i
cd /etc/rmt/ssl
FQDN=rmt.cosmocilaos.app
mkdir -p /root/rmt-ssl-backup && cp -a rmt-* /root/rmt-ssl-backup/
systemctl stop nginx rmt-server

# CA
openssl req -x509 -newkey rsa:4096 -nodes -sha256 -days 3650 \
  -keyout rmt-ca.key -out rmt-ca.crt -subj "/CN=RMT CA ${FQDN}" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"

# Certificat serveur
cat > /root/rmt-san.cnf <<CNF
[req]
distinguished_name = dn
prompt = no
[dn]
CN = ${FQDN}
[ext]
subjectAltName = DNS:${FQDN}
basicConstraints = CA:FALSE
keyUsage = critical,digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth
CNF
openssl req -new -newkey rsa:4096 -nodes -keyout rmt-server.key -out rmt-server.csr -config /root/rmt-san.cnf
openssl x509 -req -in rmt-server.csr -CA rmt-ca.crt -CAkey rmt-ca.key -CAcreateserial \
  -days 730 -sha256 -extfile /root/rmt-san.cnf -extensions ext -out rmt-server.crt
chmod 600 rmt-ca.key rmt-server.key

# Publier la CA pour les nœuds
cp rmt-ca.crt /usr/share/rmt/public/rmt.crt && chmod 644 /usr/share/rmt/public/rmt.crt

openssl verify -CAfile rmt-ca.crt rmt-server.crt                 # rmt-server.crt: OK
systemctl start rmt-server nginx
sleep 15 && curl -s http://localhost/api/health/status           # {"state":"online"} 
curl -fsS http://localhost/rmt.crt | openssl x509 -noout -subject
```

# Alternative IP only
cat > san.cnf <<'EOF'
[req]
distinguished_name = dn
req_extensions = ext
prompt = no
[dn]
CN = 192.168.0.48
[ext]
subjectAltName = IP:192.168.0.48
EOF

---

## 3. Mirrorer SL Micro 6.1 + 6.2 

```bash
rmt-cli sync
rmt-cli products list --all | grep -i micro
rmt-cli products enable SL-Micro/6.1/x86_64
rmt-cli products enable SL-Micro/6.2/x86_64
rmt-cli repos list
rmt-cli mirror                       # si "free(): invalid pointer" : relancer, ça reprend
du -sh /var/lib/rmt/public/repo/
```


## 4. Enregistrer un nœud sur le RMT 

```bash
curl -fsS http://rmt.cosmocilaos.app/rmt.crt -o /etc/pki/trust/anchors/rmt-ca.pem
update-ca-certificates
curl -sS -o /dev/null -w '%{http_code}\n' https://rmt.cosmocilaos.app/api/health/status   # 200,

SUSEConnect --cleanup               # si déjà connecté a scc
transactional-update register --url https://rmt.cosmocilaos.app #
#ou
SUSEConnect --url https://rmt.example.com
#rm -f /root/.docker/config.json      # si deja connecte a scc
#systemctl restart rke2-server

SUSEConnect -s                       # Registered
zypper lr -u                         # URLs en https://rmt.cosmocilaos.app/repo/...
```

