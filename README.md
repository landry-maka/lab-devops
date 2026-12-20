# Lab DevOps : plateforme d'observabilité et d'automatisation

Infrastructure homelab de **9 machines virtuelles** (5 distributions Linux) reproduisant une architecture d'entreprise : monitoring, centralisation des logs, automatisation, Kubernetes et gestion de configuration versionnée.

**Auteur :** Landry MAKA | **Environnement :** VirtualBox + Freebox, réseau 192.168.1.0/24

---

## Architecture

| VM | IP | OS | Rôle |
|---|---|---|---|
| alma-grafana | 192.168.1.42 | AlmaLinux 9 | Prometheus, Grafana, Loki, Promtail |
| rocky-k8s | 192.168.1.50 | Rocky Linux 9 | Kubernetes control-plane |
| ubuntu-m1 | 192.168.1.29 | Ubuntu 24.04 | Kubernetes worker |
| alma-m1 | 192.168.1.25 | AlmaLinux 9 | Kubernetes worker |
| rocky-ansible | 192.168.1.49 | Rocky Linux 9 | Contrôleur Ansible, Git, kubectl, Helm |
| ubuntu-m2 | 192.168.1.7 | Ubuntu 24.04 | Zabbix 6.4 + PostgreSQL |
| oracle-m2 | 192.168.1.13 | Oracle Linux 9 | Cible Ansible (Splunk Universal Forwarder) |
| debian-m2 | 192.168.1.48 | Debian 12 | Cible Ansible |
| alma-m2 | 192.168.1.43 | AlmaLinux 9 | Cible Ansible |

```
rocky-ansible (Ansible, Git, kubectl, Helm)
      |
      +--> 9 VMs : Node Exporter, Promtail, Zabbix Agent2
      +--> Cluster Kubernetes (rocky-k8s + ubuntu-m1 + alma-m1)

Node Exporter --> Prometheus --> Grafana --> Alertes
Promtail      --> Loki       --> Grafana
Zabbix Agent2 --> Zabbix Server (alertes, modèles Linux)
kube-state-metrics (Helm) --> Prometheus --> Grafana
```

## Réalisations

### Monitoring et logs
- **Prometheus** : 9 VMs + kube-state-metrics collectés, règles d'alerte (`NodeDown`, `HighCPU`, `DiskFull`).
- **Grafana** : sources Prometheus et Loki, dashboards Node Exporter Full (1860), logs Loki (12611), Kubernetes (15661).
- **Loki + Promtail** : logs des 9 VMs centralisés, filtrables par `host`.
- **Zabbix 6.4** : serveur PostgreSQL, 9 hôtes supervisés avec le modèle *Linux by Zabbix agent*.

### Automatisation
- **Ansible** : inventaire groupé, accès par clés SSH ed25519, playbooks idempotents (`install-zabbix-agent.yml`) gérant RHEL et Debian/Ubuntu.
- **Git / GitHub** : dépôt structuré, commits conventionnels, `.gitignore` protégeant les secrets.

### Logs cloud
- **Splunk Universal Forwarder** sur oracle-m2 : logs `/var/log/messages` envoyés en TLS vers Splunk Cloud.

### Kubernetes
- Cluster **kubeadm 1.29**, 3 nœuds, containerd, réseau Flannel.
- Pilotage à distance depuis le contrôleur Ansible (`kubectl`, `Helm`).
- **kube-state-metrics** déployé avec Helm et exposé à Prometheus via NodePort.

## Problèmes résolus (retours d'expérience)

| Problème | Cause | Solution |
|---|---|---|
| Service `status=203/EXEC` | SELinux : contexte `user_tmp_t` sur un binaire copié via `/tmp` | `chcon -t bin_t`, diagnostic avec `ausearch -m avc` |
| Promtail `permission denied` | `User=nobody` sans accès à `/tmp/positions.yaml` | Retrait de `User=nobody`, ajout de `RestartSec=5s` |
| VMs injoignables après redémarrage | Interface `enp0s3` « non gérée » par NetworkManager | Création d'un profil `nmcli` avec autoconnect |
| Worker sans internet | Pas de route par défaut | Ajout de la passerelle via `nmcli` |
| `containerd` introuvable (RHEL 9) | Paquet absent des dépôts de base | Dépôt Docker, paquet `containerd.io` |
| Versions K8s hétérogènes (1.29 / 1.30) | Dépôts différents selon la VM | Rétrogradation et `apt-mark hold` |
| Ansible `get_url` en erreur sur Ubuntu 24.04 | Incompatibilité Python 3.12 / Ansible 2.14 | Remplacement par `wget` |
| Paquet `zabbix-agent2` introuvable | Cache apt non rafraîchi après ajout du dépôt | Tâche `update_cache` explicite |
| Dashboard Grafana en N/A | Variables de requête vides à l'import | Réécriture des requêtes, dashboard alternatif |

## Structure du dépôt

```
lab-devops/
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/hosts.ini
│   └── playbooks/
├── kubernetes/
│   ├── manifests/
│   └── helm/
├── monitoring/
│   ├── prometheus/
│   └── grafana/
├── docs/
│   └── images/
└── README.md
```

## Captures d'écran

### Prometheus : cibles supervisées (9/9 UP)
![Prometheus targets](docs/images/prometheus-targets.png)

### Grafana : Node Exporter Full
![Grafana Node Exporter](docs/images/grafana-node-exporter.png)

### Grafana : dashboard Kubernetes
![Grafana Kubernetes](docs/images/grafana-kubernetes.png)

### Zabbix : 9 hôtes supervisés
![Zabbix hôtes](docs/images/zabbix-hotes.png)

### Splunk Cloud : logs d'oracle-m2
![Splunk Cloud : logs d'oracle-m2](docs/images/splunk-oracle-m2.png)

### Alertes : NodeDown (Prometheus puis Alertmanager)
![Alerte dans Prometheus](docs/images/alerte-prometheus-nodedown.png)
![Alerte dans Alertmanager](docs/images/alerte-alertmanager-nodedown.png)

## En cours / prévu

- [x] Splunk Universal Forwarder (Oracle Linux)
- [ ] AWX dans Kubernetes
- [ ] Pipeline CI/CD avec GitHub Actions
- [ ] GitOps avec ArgoCD
- [ ] Sécurité : Trivy, Falco, Vault
- [ ] Sauvegarde Kubernetes avec Velero

## Compétences mises en œuvre

Linux (Rocky, Alma, Ubuntu, Debian, Oracle) · systemd · SELinux · firewalld/ufw · SSH · Prometheus · Grafana · Loki · Zabbix · Ansible · Kubernetes · Helm · Git/GitHub · diagnostic et résolution d'incidents
