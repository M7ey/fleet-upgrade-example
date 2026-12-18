# RMT + upgrade SL Micro 6.1 → 6.2 via Fleet / SUC

Documentation :
- RMT : https://documentation.suse.com/sles/16.1/html/SLES-rmt-installing-configuring/
- Fleet : https://fleet.rancher.io/ (GitRepo : https://fleet.rancher.io/gitrepo-add)
- SUSE Edge Day 2 (SUC, OS upgrade) : https://documentation.suse.com/suse-edge/3.7/html/edge/day2-downstream-clusters.html

Légende : `[RMT]` = serveur RMT · `[NODE]` = nœud SL Micro · `[MGMT]` = cluster Rancher/Fleet · `[DS]` = cluster downstream

---

## 1. Installer le RMT `[RMT]`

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

> Si les nœuds obtiennent `Failed to connect … port 80` alors que le ping passe : c'est firewalld.
> Vérifier avec `firewall-cmd --list-all` et `ss -tlnp | grep -E ':(80|443)\b'`.

---

## 2. Refaire la CA et le certificat `[RMT]`

Le playbook génère une CA **sans nom ni `CA:TRUE`** et un certificat serveur **sans CN/SAN**. Les nœuds refusent les deux (`x509: certificate signed by unknown authority`). Re-signer uniquement le certificat serveur ne suffit pas : **il faut recréer la CA**.

Le certificat serveur doit contenir **exactement** ce que les nœuds utilisent dans l'URL :
- accès par nom → SAN `DNS:` (2.2)
- accès par IP (pas de DNS) → SAN `IP:` (2.3), sinon erreur
  `curl: (60) SSL: no alternative certificate subject name matches target ipv4 address`

### 2.1 Sauvegarde et nouvelle CA (commun aux deux cas)

```bash
sudo -i
cd /etc/rmt/ssl
mkdir -p /root/rmt-ssl-backup && cp -a rmt-* /root/rmt-ssl-backup/
systemctl stop nginx rmt-server

openssl req -x509 -newkey rsa:4096 -nodes -sha256 -days 3650 \
  -keyout rmt-ca.key -out rmt-ca.crt -subj "/CN=RMT CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
```

### 2.2 Certificat serveur — accès par nom DNS

```bash
FQDN=CHANGEME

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
```

### 2.3 Certificat serveur — accès par IP (sans DNS)

```bash
RMT_IP=CHANGETHEIP

cat > /root/rmt-san.cnf <<CNF
[req]
distinguished_name = dn
req_extensions = ext
prompt = no
[dn]
CN = ${RMT_IP}
[ext]
subjectAltName = IP:${RMT_IP}
basicConstraints = CA:FALSE
keyUsage = critical,digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth
CNF
```

### 2.4 Signer, publier, vérifier (commun aux deux cas)

```bash
cd /etc/rmt/ssl
openssl req -new -newkey rsa:4096 -nodes -keyout rmt-server.key -out rmt-server.csr -config /root/rmt-san.cnf
openssl x509 -req -in rmt-server.csr -CA rmt-ca.crt -CAkey rmt-ca.key -CAcreateserial \
  -days 730 -sha256 -extfile /root/rmt-san.cnf -extensions ext -out rmt-server.crt
chmod 600 rmt-ca.key rmt-server.key

# Publier la CA pour les nœuds
cp rmt-ca.crt /usr/share/rmt/public/rmt.crt && chmod 644 /usr/share/rmt/public/rmt.crt

openssl verify -CAfile rmt-ca.crt rmt-server.crt                 # rmt-server.crt: OK
openssl x509 -in rmt-server.crt -noout -subject -ext subjectAltName
systemctl start rmt-server nginx
sleep 15 && curl -s http://localhost/api/health/status           # {"state":"online"}
curl -fsS http://localhost/rmt.crt | openssl x509 -noout -subject
```

---

## 3. Mirrorer SL Micro 6.1 + 6.2 `[RMT]`

```bash
rmt-cli sync
rmt-cli products list --all | grep -i micro
rmt-cli products enable SL-Micro/6.1/x86_64
rmt-cli products enable SL-Micro/6.2/x86_64
rmt-cli repos list                   # SL-Micro-6.1-Pool + SL-Micro-6.2-Pool
rmt-cli mirror                       # si "free(): invalid pointer" : relancer, ça reprend
du -sh /var/lib/rmt/public/repo/
```
## 4. Enregistrer un nœud sur le RMT `[NODE]`

Remplacer `RMT` par le nom DNS ou l'IP, selon le certificat choisi en section 2.

```bash
RMT=IPACHANGER                 

# CA du RMT
curl -fsS http://${RMT}/rmt.crt -o /etc/pki/trust/anchors/rmt-ca.pem
update-ca-certificates
curl -sS -o /dev/null -w '%{http_code}\n' https://${RMT}/api/health/status   # 200

# Enregistrement
SUSEConnect -s

transactional-update register --url https://${RMT}
reboot                               # active le snapshot de transactional-update
```

Après le reboot :

```bash
SUSEConnect -s                                   # Registered
zypper lr -u                                     # URLs en https://${RMT}/repo/...
zypper migration --query --no-selfupdate         # SL Micro 6.2 
```

> `zypper migration --query` **sans** `--no-selfupdate` échoue sur SL Micro (`Read-only file system`,
> `This is a transactional-server`) : c'est normal, il essaie d'installer les patches `updatestack`.
> Pour les appliquer en amont (optionnel) :
> ```bash
> transactional-update --non-interactive run zypper --gpg-auto-import-keys ref
> transactional-update --continue --non-interactive patch
> reboot
> ```

---

## 5. Images à embarquer dans EIB `[EIB]`

Nécessaires pour que l'upgrade fonctionne depuis Fleet sur un nœud sans accès à `registry.suse.com` / `registry.rancher.com`.
Sans elles, le pod du plan reste en `ImagePullBackOff` (`TLS handshake timeout`) **après** avoir cordonné le nœud.

```yaml
embeddedArtifactRegistry:
  images:
    # Plan SUC OS upgrade
    - name: registry.suse.com/bci/bci-base:15.6
    - name: registry.rancher.com/rancher/kuberlr-kubectl:v8.1.1
    - name: registry.rancher.com/rancher/kuberlr-kubectl:v8.1.2
    # SUC
    - name: registry.rancher.com/rancher/system-upgrade-controller:v0.20.1
    - name: registry.rancher.com/rancher/system-agent:v0.15.3-suc
    - name: registry.rancher.com/rancher/system-agent-installer-rke2:v1.36.5-rke2r1
    - name: registry.rancher.com/rancher/rke2-upgrade:v1.36.5-rke2r1
    # Rancher / Fleet agents
    - name: registry.rancher.com/rancher/rancher-agent:v2.15.3
    - name: registry.rancher.com/rancher/rancher-webhook:v0.11.4
    - name: registry.rancher.com/rancher/fleet-agent:v0.16.3
    - name: registry.rancher.com/rancher/shell:v0.8.3
```

IMPORTANT: Pour retrouver les images utilisées par les plans :

```bash
grep -rhoE 'image: *[^ ]+' day2/system-upgrade-controller-plans/ | sort -u
kubectl -n cattle-system get plan -o jsonpath='{range .items[*]}{.spec.upgrade.image}{"  version="}{.spec.version}{"\n"}{end}'
```

> Si `upgrade.image` est écrit **sans tag**, SUC utilise `spec.version` comme tag : l'image à embarquer est `<image>:<version>`.

Dépannage sans rebuild (image importée à la main) :

```bash
# machine avec Internet
podman pull registry.suse.com/bci/bci-base:15.6
podman save -o bci-base-15.6.tar registry.suse.com/bci/bci-base:15.6
scp bci-base-15.6.tar root@<ip-node>:/tmp/

# [NODE]
/var/lib/rancher/rke2/bin/ctr --address /run/k3s/containerd/containerd.sock -n k8s.io images import /tmp/bci-base-15.6.tar

# [DS] relancer le pod du plan
kubectl -n cattle-system delete pod -l upgrade.cattle.io/plan
```

---

## 6. Fonctionnement de Fleet

```
git commit ──► git tag ──► git push ──► GitRepo.spec.revision = <tag> ──► Fleet clone le tag
     ──► Bundle ──► clusters ciblés (clusterSelector) ──► Plan SUC ──► nœuds ciblés (nodeSelector)
     ──► job SUC ──► transactional-update / zypper migration ──► reboot
```

- Le **GitRepo** suit une `revision` (ici un **tag Git**). Fleet ne déploie que le contenu du dépôt **à ce tag**, limité aux `paths`.
- Le **déclencheur** est le **changement de `revision`** sur le GitRepo : nouveau tag poussé, puis GitRepo pointé dessus.
- **Ne jamais déplacer un tag existant** (`git tag -f`) : Fleet peut ne pas voir la modification. Créer un nouveau tag (`-r2`, `-r3`…).
- Côté SUC : un plan est réappliqué sur un nœud quand son contenu change (`version`, secret, configmap). Les nœuds déjà passés avec la même empreinte sont ignorés (label `plan.upgrade.cattle.io/<plan>`).
- **Toujours mettre des `paths`** : un GitRepo sans `paths` déploie tout le dépôt (Longhorn, autres plans…) sur tous les clusters ciblés.

### GitRepo `[MGMT]`

```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
metadata:
  name: os-upgrade-edge-to-3-7
  namespace: fleet-default
spec:
  repo: https://github.com/M7ey/fleet-upgrade-example.git
  revision: sl-micro-6.2
  paths:
    - day2/system-upgrade-controller-plans/os-upgrade
  targets:
    - clusterSelector:
        matchLabels:
          os: outdated
```

### Plan (extrait — ciblage des nœuds)

```yaml
apiVersion: upgrade.cattle.io/v1
kind: Plan
metadata:
  name: os-upgrade-control-plane
spec:
  concurrency: 1
  jobActiveDeadlineSecs: 43200
  nodeSelector:
    matchExpressions:
      - {key: node-role.kubernetes.io/control-plane, operator: In, values: ["true"]}
      - {key: os-upgrade, operator: In, values: ["true"]}
  cordon: true
  version: "3.7.0"
  upgrade:
    image: registry.suse.com/bci/bci-base:15.6
    command: ["chroot", "/host"]
    args: ["sh", "/run/system-upgrade/secrets/os-upgrade-script/upgrade.sh"]
    envFrom:
    - configMapRef:
        name: os-upgrade-config
```

> Le secret `os-upgrade-script` et la configmap `os-upgrade-config` doivent être dans le même dossier `paths` que le plan.

---

## 7. Publier une révision (git tag / push)

```bash
cd fleet-upgrade-example
git checkout main && git pull

git add day2/system-upgrade-controller-plans/os-upgrade/
git commit -m "SUC: migration SL Micro 6.1 -> 6.2 (Edge 3.7)"

git tag -a sl-micro-6.2 -m "OS migration SL Micro 6.2"
git push origin main
git push origin sl-micro-6.2

git ls-remote --tags origin | grep sl-micro      # le tag est bien sur GitHub
```

Pointer le GitRepo sur le tag `[MGMT]` :

```bash
kubectl apply -f git-repository-os-upgrade.yaml
# ou, si le GitRepo existe déjà :
kubectl -n fleet-default patch gitrepo os-upgrade-edge-to-3-7 --type merge \
  -p '{"spec":{"revision":"sl-micro-6.2"}}'
```

> Correction après coup : nouveau commit → **nouveau tag** (`sl-micro-6.2-r2`) → nouveau `revision`.

---

## 8. Labels : déclencher l'exécution du plan

Il faut **deux niveaux de label** : le cluster (pour que Fleet livre le plan) et le nœud (pour que SUC l'exécute).

### 8.1 Cluster → `os=outdated` `[MGMT]`

```bash
kubectl -n fleet-default get clusters.fleet.cattle.io --show-labels
kubectl -n fleet-default label clusters.fleet.cattle.io <cluster-id> os=outdated   
```

> Rancher peut réécrire les labels du cluster Fleet. Pour un label durable, l'ajouter dans Rancher :
> **Cluster Management → cluster → Edit Config → Labels**, 

### 8.2 Nœud → `os-upgrade=true` `[DS]`

```bash
kubectl get nodes --show-labels | grep -E 'control-plane|os-upgrade'
kubectl label node <node> os-upgrade=true
```

Le nœud doit aussi porter `node-role.kubernetes.io/control-plane=true` (posé automatiquement par RKE2 sur les serveurs).

### 8.3 Après l'upgrade : retirer les labels

```bash
kubectl label node <node> os-upgrade-                                              # [DS]
kubectl -n fleet-default label clusters.fleet.cattle.io <cluster-id> os-           # [MGMT]
```

---

## 9. Suivre l'upgrade

### Fleet `[MGMT]`

```bash
kubectl -n fleet-default get gitrepo -w                # COMMIT = hash du tag, READY 1/1
kubectl -n fleet-default get bundles
kubectl get bundledeployments -A
kubectl -n cattle-fleet-system logs deploy/fleet-controller -f
kubectl -n cattle-fleet-system logs deploy/gitjob -f
```

### SUC `[DS]`

```bash
kubectl get plans -A
kubectl -n cattle-system get plan os-upgrade-control-plane -o yaml     # status
kubectl -n cattle-system get jobs,pods -l upgrade.cattle.io/plan -w
kubectl -n cattle-system logs -f -l upgrade.cattle.io/plan --max-log-requests 10
kubectl -n cattle-system describe pod -l upgrade.cattle.io/plan        # events (ImagePull…)
kubectl -n cattle-system logs deploy/system-upgrade-controller -f
kubectl get nodes -o wide -w                                           # SchedulingDisabled puis OS-IMAGE 6.2
```

### Sur le nœud `[NODE]`

```bash
systemctl list-units --all | grep -E 'os-(migration|pkg-update)'
journalctl -f -u os-migration.service
tail -f /var/log/transactional-update.log
snapper list

# après reboot
cat /etc/os-release                  # 6.2 Fancy name doit apparaître
SUSEConnect -s
```

> `Unit os-migration.service could not be found` = le pod du plan n'a pas encore tourné : remonter la chaîne Fleet → Plan → labels.

---

## 10. Dépannage

| Symptôme | Cause | Correction |
|---|---|---|
| `curl: (6) Could not resolve host` | Pas de DNS | Utiliser l'IP (cert section 2.3) ou ajouter une entrée `/etc/hosts` |
| `Failed to connect … port 80` (ping OK) | firewalld sur le RMT | `firewall-cmd --permanent --add-service={http,https} && firewall-cmd --reload` |
| `no alternative certificate subject name matches target ipv4 address` | IP absente du SAN | Refaire le certificat serveur (section 2.3) |
| `zypper migration` : `Read-only file system` | Système transactionnel | `--no-selfupdate` ou passer par `transactional-update` |
| GitRepo `Git Updating`, erreur Longhorn `basic credential not found` | GitRepo sans `paths` qui parcourt tout le dépôt | Ajouter `paths`, ou supprimer le GitRepo en trop |
| GitRepo `generation is N, but latest observed generation is N-1` | Fleet n'a pas encore traité la modif | Attendre ~1 min ou **Force Update** |
| Pod du plan `ImagePullBackOff` / `TLS handshake timeout` | Image absente, pas d'accès registre | Embarquer l'image dans EIB (section 5) ou l'importer à la main |
| Nœud bloqué `SchedulingDisabled` | `cordon: true` exécuté puis échec | Corriger, puis `kubectl uncordon <node>` si abandon |
| Pulls d'images cassés après enregistrement | `/root/.docker/config.json` écrit par SUSEConnect | `rm -f /root/.docker/config.json` (revérifier après la migration) |
