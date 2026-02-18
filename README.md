## Systemanforderungen

Für einen VPS mit Docker und Pangolin reichen minimale Ressourcen aus: [reddit](https://www.reddit.com/r/VPS/comments/1lo7l9t/ukeu_budget_vps_for_pangolin_tunnelreverse_proxy/)
- **1 vCPU**
- **1 GB RAM**
- **8-10 GB SSD**
- **Öffentliche IPv4-Adresse** (zwingend erforderlich)
- **KVM oder Docker-kompatible Virtualisierung** (kein OpenVZ) [reddit](https://www.reddit.com/r/VPS/comments/1lo7l9t/ukeu_budget_vps_for_pangolin_tunnelreverse_proxy/)

## Installation

### 1. Pangolin installieren
Der Pangolin-Installer richtet automatisch alle Docker-Container ein: [thomaswildetech](https://thomaswildetech.com/blog/2025/07/10/setting-up-pangolin-on-a-vps/)

```bash
curl -fsSL https://static.pangolin.net/get-installer.sh | bash
sudo ./installer
```

Der Installer führt dich durch die Konfiguration und erstellt automatisch die Docker-Compose-Umgebung mit folgenden Containern: [docs.pangolin](https://docs.pangolin.net/self-host/quick-install)
- Pangolin (Hauptanwendung)
- Gerbil (Tunnel-Client)
- Traefik (Reverse Proxy)
- CrowdSec (Security) [thomaswildetech](https://thomaswildetech.com/blog/2025/07/10/setting-up-pangolin-on-a-vps/)

### 2. Firewall-Ports öffnen
Erforderliche Ports: [reddit](https://www.reddit.com/r/selfhosted/comments/1jivo69/pangolin_how_to_do_it_right_on_vps_with_proxmox/)
- **443** (HTTPS)
- **80** (HTTP)
- **51820** (WireGuard-Tunnel)

## Architektur-Empfehlung

Wenn du weitere Services per Docker betreiben möchtest, empfiehlt es sich, diese **in separaten VMs oder LXC-Containern** zu betreiben, nicht auf derselben VM wie Pangolin. Das erleichtert Backups und Trennung der Dienste. [reddit](https://www.reddit.com/r/selfhosted/comments/1jivo69/pangolin_how_to_do_it_right_on_vps_with_proxmox/)

Pangolin unterstützt sowohl AMD64 als auch ARM64-Architekturen. [docs.pangolin](https://docs.pangolin.net/self-host/quick-install)
