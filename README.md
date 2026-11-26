
# Marzban & Xray Core — VPS Hosting Guides

Practical guides for installing, configuring, and managing **Marzban and Xray Core** on Linux VPS and VDS servers.

This repository provides educational resources covering Marzban installation on Ubuntu, Xray proxy protocols, user management, and comparisons with alternative management panels.

Documentation and tutorials are maintained as part of the [SmartVDS](https://smartvds.org/) independent server hosting knowledge base.

## What Is Marzban?

Marzban is an open-source web management panel built around Xray Core.

It provides a convenient interface for administrators to manage proxy users, subscription links, traffic quotas, expiration dates, and Xray connection configurations.

Marzban supports configurations involving popular Xray protocols, including:

- **VLESS** — a lightweight protocol used with modern Xray transports.
- **VMess** — an authenticated proxy protocol from the V2Ray ecosystem.
- **Trojan** — a proxy protocol commonly deployed with TLS.
- **Shadowsocks** — an encrypted proxy protocol supported by many clients.

Marzban handles administrative tasks, while Xray Core processes the actual network connections.

**Read the full guide:**  
[What Is Marzban and How Does It Work?](https://smartvds.org/hosting-basics/marzban-panel/)

## Marzban Guides

### 1. Install Marzban on Ubuntu Server

Learn how to prepare an Ubuntu VPS and deploy Marzban using its official installation method.

Topics include:

- Server requirements and preparation
- Docker-based installation
- Initial administrator configuration
- Web dashboard access
- Secure HTTPS configuration
- Basic installation verification

**Tutorial:**  
[How to Install Marzban on Ubuntu Server](https://smartvds.org/software-setup-guides/install-marzban-ubuntu-server/)

### 2. Configure Marzban and Xray Protocols

After installation, Xray inbounds and user access must be configured correctly.

This guide covers:

- Xray inbound configuration
- VLESS, VMess, Trojan, and Shadowsocks
- User accounts and traffic limits
- Subscription links and QR codes
- Client connection settings
- Basic connectivity troubleshooting

**Tutorial:**  
[How to Configure Marzban Panel and Xray Protocols](https://smartvds.org/software-setup-guides/configure-marzban-panel-xray-protocols/)

### 3. Marzban vs 3x-ui

Marzban and 3x-ui are two management panels used with Xray Core.

Although both support proxy administration, they offer different management workflows.

| Feature | Marzban | 3x-ui |
|---|---|---|
| Xray Core integration | Yes | Yes |
| Web management interface | Yes | Yes |
| User traffic management | Yes | Yes |
| Subscription management | Yes | Yes |
| Multi-node capabilities | Yes | Available features vary |
| Primary focus | User and subscription management | Xray configuration and administration |

The best choice depends on your deployment requirements, preferred administration workflow, and network architecture.

**Comparison:**  
[Marzban vs 3x-ui: Which Xray Panel Should You Choose?](https://smartvds.org/hosting-basics/marzban-vs-3x-ui/)

## Choosing a VPS for Marzban

Marzban can be deployed on a Linux virtual server with sufficient resources for the management panel, Xray Core, and expected connections.

Important factors include:

- **CPU:** Resources for handling concurrent connections and encryption.
- **RAM:** Memory for the operating system, containers, and services.
- **Storage:** Space for Docker images, configuration files, and logs.
- **Network:** Available bandwidth, latency, and traffic allowances.
- **Location:** A data center suitable for your connection requirements.
- **Security:** Firewall configuration, SSH protection, and system updates.

Actual requirements vary depending on user count, connection volume, enabled protocols, and deployment architecture.

## Security Recommendations

When operating Marzban on a VPS:

1. Keep Ubuntu, Docker, Marzban, and Xray Core updated.
2. Protect the administrative dashboard with HTTPS or restricted access.
3. Use strong credentials for administrative accounts.
4. Expose only the network ports required for your deployment.
5. Treat subscription URLs and QR codes as sensitive credentials.
6. Back up persistent configuration and application data.
7. Monitor service status, resource consumption, and logs.

## Additional Documentation

Explore the [SmartVDS Marzban Guide on GitBook](https://smartvds.gitbook.io/smartvds-docs/marzban-guide) for an organized overview of the installation, configuration, and comparison resources.

## About SmartVDS

[SmartVDS.org](https://smartvds.org/) is an independent server hosting catalog covering VPS, VDS, dedicated servers, GPU hosting, and specialized infrastructure.

The project also publishes practical tutorials about Linux server administration, virtualization, networking, Docker, VPN technologies, and self-hosted software.

**Website:** https://smartvds.org/

---

*Educational documentation maintained for the SmartVDS project.*
