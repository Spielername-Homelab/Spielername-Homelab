# 👋 Hi, I'm Spielername

I break things on weekends so they run flawlessly and highly available on weekdays. I'm a DevOps and bare-metal enthusiast with a passion for high-density, low-power cluster architectures and data ownership.

Currently transforming a massive hospital-surplus haul of old thin clients into a hyper-efficient Kubernetes setup.

---

### 💻 The Current Setup: 12-Node K3s Cluster
Turning cheap office hardware into an enterprise-grade home datacenter because using standard servers would be too easy.

*   🏗️ **Architecture:** 3 Availability Zones across 3x 10" mini-racks (Symmetrical layout: 4 nodes per rack).
*   🌐 **Networking:** Spine-Leaf topology with multi-switch cascading, Traefik Ingress & `kube-vip` for control-plane redundancy.
*   💾 **Storage:** Distributed **Longhorn** volumes replicated over local SSDs.
*   ⚡ **The Target:** Pure high-availability on a minimal power budget.

> *"Why use one powerful server when you can use twelve tiny ones?"*

---

### 🛠️ Tech Stack & Tools

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat-square&logo=docker&logoColor=white)
![Nextcloud](https://img.shields.io/badge/Nextcloud-0082C9?style=flat-square&logo=Nextcloud&logoColor=white)
![Wireguard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=WireGuard&logoColor=white)

*   **Orchestration:** K3s, Rancher, kube-vip
*   **Self-Hosting:** Migrating completely away from Big Tech (Google Photos/OneDrive) to local instances of **Immich** and **Nextcloud**.
*   **CI/CD:** Deploying self-hosted GitLab pipelines on DDR3-SODIMM lifesavers.

---

### 🎯 Next Steps
*   [ ] Upgrade all thin client nodes to maximum RAM.
*   [ ] Achieve 100% automated failover with Zero-Ad internet via HA Pi-hole.
*   [ ] Fully migrate the remaining cloud backups to local iron.

🛸 *If it can't run GitLab on an office thin client, you aren't optimizing hard enough.*
