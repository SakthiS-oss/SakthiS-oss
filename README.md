# Hi, I'm Sakthi 👋

**Computer Engineering @ University of Maryland · Cybersecurity Specialization**

🐧 **Systems & infrastructure:** Linux (RHEL), AWS, Azure, Terraform, CloudFormation, Kubernetes, CI/CD

🌐 **Networking:** routing, NAT, DNS/DHCP, firewalls, VPNs, and packet-level troubleshooting

🔐 **Security:** threat modeling, secure CI/CD, SSRF and prompt-injection defense

🤖 **AI:** RAG agents and LLM-powered triage, kept safe from untrusted input

---

### 🚀 Featured Projects

### 🧪 [Network Labs](https://github.com/SakthiS-oss/Network-Labs) · Linux × Networking × Cloud
A RHEL 10 lab where one VM is the other's entire network (router, firewall, DHCP, DNS, NAT), extended into AWS over a site-to-site VPN. Each challenge breaks one piece on purpose and traces the failure with packet captures, kernel counters, and logs.

- Traced where packets stopped when forwarding and NAT were removed, and why one failed instantly while the other timed out
- Measured TCP slowing ~230× at 10% packet loss, with most of the time stalled on retransmission timeouts
- Fixed a path MTU black hole that broke TLS handshakes, cutting a failing upload from a 15 s timeout to 0.19 s with MSS clamping
- Built a WireGuard tunnel from the lab into a private AWS subnet with CloudFormation: routed both ways with no NAT, one inbound UDP port, and no SSH exposed (SSM only)

### 🧪 [NukeSandbox](https://github.com/SakthiS-oss/NukeSandbox) · Security × Cloud × AI
A URL triage service that opens suspicious links in disposable, locked-down containers and turns what happens into plain-English risk reports with Gemini.

- Runs each link in a capability-dropped, read-only container, with SSRF defenses like DNS pinning and per-hop redirect checks
- Ships through GitHub Actions with pytest, Semgrep, and Trivy gates, then deploys to Azure Container Apps via Terraform and OIDC with no stored credentials
- An alternate Kubernetes path adds Cosign signing, SPDX SBOMs, and Prometheus/Grafana monitoring

---

### 💼 Currently
**DevOps Engineer · UMD App Dev Club (client: MITRE):** containerizing and designing AWS infrastructure for SCOUT, a cyber-policy platform, and building a RAG agent that maps global cyber policies by country and category.

---

## 🛠️ Tech Stack

| Category | Tools |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) ![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/-C%2B%2B-00599C?logo=c%2B%2B&logoColor=white) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/-SQL-4479A1?logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/-Bash-4EAA25?logo=gnubash&logoColor=white) ![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?logo=powershell&logoColor=white) |
| **Systems & Networking** | ![Red Hat](https://img.shields.io/badge/-RHEL-EE0000?logo=redhat&logoColor=white) ![Linux](https://img.shields.io/badge/-Linux-FCC624?logo=linux&logoColor=black) ![WireGuard](https://img.shields.io/badge/-WireGuard-88171A?logo=wireguard&logoColor=white) ![Wireshark](https://img.shields.io/badge/-Wireshark-1679A7?logo=wireshark&logoColor=white) ![tcpdump](https://img.shields.io/badge/-tcpdump-4B5563) ![nftables](https://img.shields.io/badge/-nftables_%2F_firewalld-4B5563) ![dnsmasq](https://img.shields.io/badge/-dnsmasq-4B5563) |
| **Cloud & DevOps** | ![AWS](https://img.shields.io/badge/-AWS-232F3E?logo=amazon-aws&logoColor=white) ![Azure](https://img.shields.io/badge/-Azure-0089D6?logo=microsoft-azure&logoColor=white) ![Terraform](https://img.shields.io/badge/-Terraform-844FBA?logo=terraform&logoColor=white) ![CloudFormation](https://img.shields.io/badge/-CloudFormation-FF4F8B) ![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/-Grafana-F46800?logo=grafana&logoColor=white) |
| **Security** | ![Semgrep](https://img.shields.io/badge/-Semgrep-2D3748?logo=semgrep&logoColor=white) ![Trivy](https://img.shields.io/badge/-Trivy-1904DA) ![Cosign](https://img.shields.io/badge/-Cosign%20%2F%20Sigstore-4B5563) ![MITRE ATT&CK](https://img.shields.io/badge/-MITRE_ATT%26CK-B22222) ![Ghidra](https://img.shields.io/badge/-Ghidra-C8102E) ![Kali Linux](https://img.shields.io/badge/-Kali_Linux-557C94?logo=kalilinux&logoColor=white) |
| **Apps, AI & Hardware** | ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/-Next.js-000000?logo=nextdotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?logo=mongodb&logoColor=white) ![Gemini API](https://img.shields.io/badge/-Gemini_API-8E75B2?logo=googlegemini&logoColor=white) ![Arduino](https://img.shields.io/badge/-Arduino-00878F?logo=arduino&logoColor=white) |

---

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=SakthiS-oss&layout=compact&theme=dracula&count_private=true&hide_progress=false" alt="Top Languages" />
</p>

## 📫 Connect
<p align="center">
  <a href="https://linkedin.com/in/sakthi-sadayappan">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>
