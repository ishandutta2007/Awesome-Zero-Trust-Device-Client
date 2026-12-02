<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Zero Trust Device Client - Curated ZTNA, SASE & Open-Source Endpoint Agents" width="100%" />
</p>

<h1 align="center">🛡️ Awesome Zero Trust Device Client</h1>

<p align="center">
  <strong>Curated List of Top Zero Trust Device Clients, ZTNA Endpoint Agents, SASE Connectors &amp; Open-Source Mesh Tunneling Projects</strong><br/>
  <em>Focused on Endpoint Identity Verification, Continuous Device Posture Checks &amp; Encrypted Private Network Access</em><br/>
  <sub>🗓️ Last updated: December 2026</sub>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=whiee" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-Device-Client/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Zero-Trust-Device-Client?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-Device-Client/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Zero-Trust-Device-Client?style=flat-square&color=blue" alt="GitHub forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-Device-Client/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Zero-Trust-Device-Client?style=flat-square&color=green" alt="License"/></a>
  <a href="#-how-to-contribute"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

This repository is a comprehensive, SEO-indexed directory of **Zero Trust Device Clients**, **Zero Trust Network Access (ZTNA) endpoint agents**, **Secure Access Service Edge (SASE) connectors**, and **open-source WireGuard / overlay mesh clients**. These endpoint agents run across Windows, macOS, Linux, iOS, Android, and servers to enforce continuous **identity authentication (SSO/MFA)**, **device posture verification** (OS patch level, disk encryption, TPM/Secure Enclave, EDR health), and **least-privilege encrypted tunneling** to private applications—replacing legacy perimeter VPNs with *"never trust, always verify"* access control.

Whether you are an enterprise security architect evaluating **Cloudflare One (WARP)**, **Zscaler Client Connector**, **Palo Alto GlobalProtect / Prisma Access**, **Cisco Secure Client**, **Netskope One**, **Check Point Harmony SASE**, **Tailscale**, or **Twingate**, or a homelabber and DevSecOps engineer deploying self-hosted **Headscale**, **NetBird**, **OpenZiti**, **Nebula**, **Firezone**, or **OpenNHP**, this guide compares pricing, free-tier limits, vendor scale, and GitHub community traction in one place.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted ZTNA & SASE Device Clients](#️-saas--hosted-ztna--sase-device-clients)
- [🔓 Open-Source GitHub Projects (Sorted by Stars)](#-open-source-github-projects-sorted-by-stars)
- [🧩 Choosing the Right Zero Trust Client Architecture](#-choosing-the-right-zero-trust-client-architecture)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** Standalone **Zero Trust Network Access (ZTNA)** software and endpoint access solutions represent an estimated **~$1.6B–$2.4B market in 2026** (up from ~$1.3B–$2.0B in 2025, growing at **~22%–25% CAGR**), while the broader **SASE / SSE platform ecosystem** incorporating ZTNA endpoint agents spans **~$39B–$47B in 2026**.
- **Market Structure (Moderately Concentrated Core, Fragmented Long Tail):** The enterprise segment is **moderately concentrated** around multi-billion-dollar SASE platform incumbents (**Cisco**, **Palo Alto Networks**, **Zscaler**, **Cloudflare**, **Check Point**, and **Netskope**) rather than a single winner-take-all monopoly, while the developer, SMB, and self-hosted layers remain **vibrantly fragmented** with fast-growing WireGuard mesh platforms (**Tailscale**, **Twingate**) and open-source control planes (**Headscale**, **NetBird**, **Firezone**, **OpenZiti**).

---

## ☁️ SaaS / Hosted ZTNA & SASE Device Clients

> Sorted in **descending order by Company Size (Annual Revenue / Valuation)** based on latest FY2025–FY2026 financial filings and market disclosures.

| 🏢 Product & Vendor | 📝 Overview & Capabilities | 💵 Pricing (Starting Tier) | 🆓 Free Tier / Trial Limit | 📈 Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco Secure Client (AnyConnect + ZTA)](https://www.cisco.com/)** <br/>*Cisco Systems* | Unified enterprise agent combining AnyConnect VPN with Cisco Secure Access ZTA; requires TPM 2.0 or Apple Secure Enclave and integrates SAML SSO & posture checks. | From **~£90.55/user/yr (~$115/user/yr, ~$9.60/user/mo)** via Cisco Secure Access public framework listings (50-user minimum; companion Cisco Duo starts at **$3/user/mo**). | **30-day free trial** for Cisco Secure Access (ZTNA, SWG & CASB evaluation via Cisco Security Cloud registration; no perpetual free tier). | **$63.33B** FY2026 annual revenue ($56.65B FY2025) |
| **[Palo Alto GlobalProtect (Prisma Access)](https://www.paloaltonetworks.com/)** <br/>*Palo Alto Networks* | Endpoint agent for Prisma Access & NGFW establishing IPSec/SSL tunnels with Host Information Profile (HIP) device posture reporting and pre-logon modes. | From **$70/user/yr (~$5.83/user/mo)** for Prisma Access Mobile User Business Edition; **$120/user/yr ($10/user/mo)** for ZTNA Edition. | **30-day PoC / evaluation** via sales or authorized partner (up to 60 days scoped; no perpetual free tier). | **$11.48B** FY2026 annual revenue (~$301B market cap) |
| **[Zscaler Client Connector (ZPA)](https://www.zscaler.com/)** <br/>*Zscaler* | Lightweight endpoint connector performing device posture checks and forwarding app traffic via Z-Tunnel 2.0 (DTLS/TLS) to Zscaler's Zero Trust Exchange. | From **~$140/user/yr (~$11.67/user/mo)** for standalone ZPA (Carahsoft 50–99 user Business list ~$160–$165/user/yr). | **30-day free trial / PoC** (extendable up to 90-day scoped enterprise evaluation; no perpetual free tier). | **$3.35B** FY2026 annual revenue ($3.77B ARR; ~$39B market cap) |
| **[Check Point Harmony SASE (formerly Perimeter 81)](https://www.perimeter81.com/)** <br/>*Check Point Software* | SASE device agent for encrypted private access and internet security across Windows, macOS, and Linux with MDM silent rollout and agentless BYOD support. | From **$8/user/mo** (Essentials plan, 10-user minimum; Premium from **$12/user/mo**; dedicated gateways +**$40/mo** each). | **14-day guided PoC / trial** arranged via sales or certified Check Point partner (no perpetual free tier). | **~$2.7B–$2.8B** TTM 2026 revenue (~$2.55B in 2025; ~$16B–$17B market cap) |
| **[Cloudflare One Client (formerly WARP)](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/)** <br/>*Cloudflare* | Cross-platform endpoint agent routing traffic over Cloudflare's global edge for identity-aware ZTNA, DNS/SWG filtering, and device posture enforcement. | From **$7/user/mo** on Pay-as-you-go (billed monthly; unlimited users, 30-day log retention). | **Free forever up to 50 users** (hard user cap; 24-hr log retention, 2 read-only CASB integrations, ~150k DNS queries/seat/mo). | **$2.17B** FY2025 annual revenue (~$2.87B FY2026 guidance; ~$101B+ market cap) |
| **[Netskope One Client (Private Access)](https://www.netskope.com/)** <br/>*Netskope* | Unified endpoint agent steering traffic to Netskope's NewEdge network for concurrent Layer-7 ZTNA, SWG, CASB, and DLP with continuous posture checks. | From **$11.43/user/mo (~$137/user/yr)** standard list rate on AWS Marketplace (100-user Private Access baseline block). | **14-day hands-on test drive** or **up to 30-day PoC evaluation** via sales/partners (no perpetual free tier). | **$709M** FY2026 annual revenue ($811M ARR; ~$8.79B IPO valuation) |
| **[Tailscale Client](https://tailscale.com/)** <br/>*Tailscale* | WireGuard-based zero-config mesh VPN client authenticating via IdP with default-deny ACLs/grants; also pairs with self-hosted Headscale control servers. | From **$8/active user/mo** (Standard plan, up to 10 ACL groups; Premium at **$18/active user/mo**). | **Free forever up to 6 users** (unlimited personal devices, 50 tagged resources, 3 ACL groups, 1,000 ephemeral resource min/mo). | **$1.5B** valuation (~$19M–$45M+ est. ARR; $160M Series C) |
| **[Twingate Client](https://www.twingate.com/)** <br/>*Twingate* | Modern ZTNA endpoint app and CLI (Windows, macOS, Linux, mobile) providing split-tunnel private resource access and device posture enforcement. | From **$5/user/mo** (Teams/Business tiers range **$5–$10/user/mo** billed annually). | **Free forever up to 5 users & 50 resources** (plus 1-year free Enterprise for up to 50 users via Twingate for Startups). | **$400M** valuation (~$12M–$13M est. ARR) |
| **[OpenVPN Connect (CloudConnexa / Access Server)](https://openvpn.net/)** <br/>*OpenVPN Inc.* | Official client supporting managed CloudConnexa ZTNA and self-hosted Access Server with SAML SSO, device posture checks, split tunneling, and kill switch. | From **$7/seat/mo** billed annually for CloudConnexa Essential (Premium from **$9.50/seat/mo**). | **Free forever up to 5 seats** on CloudConnexa (or **2 free concurrent connections** indefinitely on self-hosted Access Server). | **~$18M–$50M** est. annual revenue (private; 20,000+ orgs) |

---

## 🔓 Open-Source GitHub Projects (Sorted by Stars)

> Every repository below is verified via GitHub and sorted in **descending order by Stars_Count**. Click any Stars_Badge to visit that project's GitHub Stargazers page!

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  Self-hosted, open-source implementation of the Tailscale control server (`BSD-3-Clause`). Pairs directly with the official open-source Tailscale endpoint clients for full control over WireGuard mesh coordination and ACLs without SaaS lock-in.

- **[Tailscale Client](https://github.com/tailscale/tailscale)** [![GitHub_Stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  Official open-source WireGuard mesh client, CLI (`tailscale`), and node daemon (`tailscaled`) (`BSD-3-Clause`). Works seamlessly with both Tailscale's control plane and self-hosted Headscale deployments across Linux, macOS, Windows, and mobile.

- **[NetBird Client](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Zero Trust overlay network client powered by peer-to-peer WireGuard with SSO, MFA, granular access policies, and posture checks (OS version, client version, running processes) via outbound-only connections.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Open-source authentication and authorization server (`Apache-2.0`) providing SSO, MFA (WebAuthn/TOTP), and OpenID Connect for reverse proxies in clientless Zero Trust access stacks.

- **[Pangolin](https://github.com/fosrl/pangolin)** [![GitHub_Stars](https://img.shields.io/github/stars/fosrl/pangolin?style=social&color=white)](https://github.com/fosrl/pangolin/stargazers)  
  Modern self-hosted tunneled reverse proxy and Zero Trust access platform using WireGuard-based site-to-site and client tunnels with identity-based rules to expose private apps securely.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Identity-first Zero Trust infrastructure access plane (`AGPL-3.0`) featuring the `tsh` endpoint client, hardware-backed Device Trust checks, and short-lived cryptographic certificates for SSH, Kubernetes, databases, and web apps.

- **[Nebula](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers)  
  Scalable, Noise-protocol-based Zero Trust overlay networking client and lighthouse (`MIT`) originally created at Slack, authenticating every host via signed cryptographic certificates and group firewall rules.

- **[ZeroTierOne](https://github.com/zerotier/ZeroTierOne)** [![GitHub_Stars](https://img.shields.io/github/stars/zerotier/ZeroTierOne?style=social&color=white)](https://github.com/zerotier/ZeroTierOne/stargazers)  
  Cross-platform virtual Ethernet switch and mesh endpoint client with programmable flow rules, cryptographic node identity, and self-hostable network controllers.

- **[cloudflared (Cloudflare Tunnel Client)](https://github.com/cloudflare/cloudflared)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=social&color=white)](https://github.com/cloudflare/cloudflared/stargazers)  
  Official open-source Cloudflare Tunnel daemon and client (`Apache-2.0`) establishing outbound-only encrypted tunnels and client-side Zero Trust TCP/SSH/RDP proxy connections through Cloudflare Access.

- **[AmneziaVPN Client](https://github.com/amnezia-vpn/amnezia-client)** [![GitHub_Stars](https://img.shields.io/github/stars/amnezia-vpn/amnezia-client?style=social&color=white)](https://github.com/amnezia-vpn/amnezia-client/stargazers)  
  Open-source, self-hosted cross-platform desktop and mobile VPN client (`GPL-3.0`) supporting WireGuard, obfuscated AmneziaWG, OpenVPN, Cloak, and Xray for censorship-resistant private tunneling.

- **[OpenNHP](https://github.com/OpenNHP/opennhp)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenNHP/opennhp?style=social&color=white)](https://github.com/OpenNHP/opennhp/stargazers)  
  Lightweight, cryptography-powered Network-Infrastructure Hiding Protocol (NHP) toolkit (`Apache-2.0`, IETF draft) that enforces authentication-before-connect so IPs, ports, and domains stay invisible to unauthorized scanners.

- **[Firezone](https://github.com/firezone/firezone)** [![GitHub_Stars](https://img.shields.io/github/stars/firezone/firezone?style=social&color=white)](https://github.com/firezone/firezone/stargazers)  
  High-performance WireGuard-based Zero Trust remote access platform (`Apache-2.0`) with native Rust/Swift/Kotlin endpoint clients, IdP SSO, and fine-grained resource access policies.

- **[innernet](https://github.com/tonarino/innernet)** [![GitHub_Stars](https://img.shields.io/github/stars/tonarino/innernet?style=social&color=white)](https://github.com/tonarino/innernet/stargazers)  
  Rust-based private mesh network system (`MIT`) built directly on WireGuard, organizing endpoints into hierarchical CIDR blocks with fine-grained peer-to-peer association rules.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Context- and identity-aware Zero Trust access proxy (`Apache-2.0`) offering clientless web access as well as `pomerium-cli` for tunneled TCP/SSH connections and device identity checks.

- **[wireguard-go](https://github.com/WireGuard/wireguard-go)** [![GitHub_Stars](https://img.shields.io/github/stars/WireGuard/wireguard-go?style=social&color=white)](https://github.com/WireGuard/wireguard-go/stargazers)  
  Official userspace Go implementation of the WireGuard encrypted tunnel protocol (`MIT`), serving as the cross-platform transport foundation inside Tailscale, NetBird, and custom ZTNA clients.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Programmable, open-source Zero Trust overlay network (`Apache-2.0`) providing dark-service endpoints, mTLS identity enrollment, and `ziti-edge-tunnel` clients across desktop, mobile, and server environments.

- **[Aether](https://github.com/CluvexStudio/Aether)** [![GitHub_Stars](https://img.shields.io/github/stars/CluvexStudio/Aether?style=social&color=white)](https://github.com/CluvexStudio/Aether/stargazers)  
  Rust userspace WARP/MASQUE proxy client (`AGPL-3.0`) exposing a local SOCKS5 proxy; supports Cloudflare Zero Trust enrollment via `--team` (email OTP, service token, JWT) across Linux, macOS, Android/Termux, and OpenWrt.

- **[Pritunl Client](https://github.com/pritunl/pritunl-client)** [![GitHub_Stars](https://img.shields.io/github/stars/pritunl/pritunl-client?style=social&color=white)](https://github.com/pritunl/pritunl-client/stargazers)  
  Open-source cross-platform OpenVPN and WireGuard endpoint client featuring SSO authentication, 2FA integration, and automated profile management for Pritunl enterprise VPN/ZTNA servers.

- **[wireguard-tools](https://github.com/WireGuard/wireguard-tools)** [![GitHub_Stars](https://img.shields.io/github/stars/WireGuard/wireguard-tools?style=social&color=white)](https://github.com/WireGuard/wireguard-tools/stargazers)  
  Official WireGuard userspace utilities (`wg`, `wg-quick`, `GPL-2.0`) for configuring kernel and userspace WireGuard interfaces on Linux, BSD, and macOS endpoints.

- **[OpenZiti Go SDK (`sdk-golang`)](https://github.com/openziti/sdk-golang)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/sdk-golang?style=social&color=white)](https://github.com/openziti/sdk-golang/stargazers)  
  SDK for embedding Zero Trust connectivity directly inside Go applications (`Apache-2.0`), enabling apps to dial or bind dark services with x509, JWT, and device posture submission without a separate OS tunnel.

- **[OpenZiti Desktop Edge for Windows](https://github.com/openziti/desktop-edge-win)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/desktop-edge-win?style=social&color=white)](https://github.com/openziti/desktop-edge-win/stargazers)  
  Native Windows Zero Trust endpoint client (`Apache-2.0`) for OpenZiti networks, supporting MFA enrollment, posture checks, and transparent service interception.

- **[cl-ztna](https://github.com/cl-03/cl-ztna)** [![GitHub_Stars](https://img.shields.io/github/stars/cl-03/cl-ztna?style=social&color=white)](https://github.com/cl-03/cl-ztna/stargazers)  
  Zero Trust Network Access desktop client implemented in Common Lisp, compatible with the Chint Trusted Access protocol with TLS/DTLS tunneling, TAP integration, split DNS, and Windows GUI support.

---

## 🧩 Choosing the Right Zero Trust Client Architecture

- **Self-Hosted WireGuard Mesh:** Combine **Headscale + Tailscale Client**, **NetBird**, **Firezone**, or **innernet** for identity-aware, peer-to-peer encrypted device connectivity without per-seat SaaS fees.
- **Application-Embedded & Dark-Service ZTNA:** Choose **OpenZiti (`ziti` / `sdk-golang`)** when services should have zero open listening ports on the public internet and posture checks must happen inside the app layer.
- **Infrastructure Hiding (SPA / NHP):** Pair **OpenNHP** in front of firewalls and gateways to enforce cryptographic authentication-before-connect.
- **Clientless & Hybrid Reverse-Proxy Access:** Use **Pomerium**, **Pangolin**, **Authelia**, or **cloudflared** when browser-based SSO and short-lived certificates eliminate the need for heavy endpoint VPN agents.
- **Censorship-Resistant & Filtered Networks:** Deploy **Aether** (MASQUE over HTTP/3 & HTTP/2 with Cloudflare Zero Trust support) or **AmneziaVPN Client** (AmneziaWG / Xray).

---

## 🤝 How to Contribute

Contributions are welcome! Help keep this list accurate and up to date:

1. **Fork** this repository.
2. **Edit** `README.md` following the existing SaaS table columns or Open-Source star-sorted list format.
3. **Include** the official project/product link, a concise factual description, and verified pricing/free-tier details (for SaaS) or a `style=social&color=white` Stars_Badge linking to `/stargazers` (for Open-Source).
4. **Submit a Pull Request** with a brief summary of your addition or update.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-Device-Client&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-Device-Client&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome-Zero-Trust-Device-Client**! 🙏

If this curated list helped you evaluate a ZTNA client, architect a Zero Trust network, or discover an open-source endpoint agent:
- ⭐ **Star** this repository to help others find it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your security, DevSecOps, and homelab communities
- ☕ **Buy me a coffee** on the **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!

---

## ⚠️ Disclaimer

- This is a **community-curated** directory — neither exhaustive nor an endorsement of any commercial or open-source vendor.
- Zero Trust device clients require elevated OS privileges (network extensions, packet filters, or TUN/TAP drivers) to intercept and tunnel endpoint traffic; audit permissions and source code before deploying.
- Strict device posture policies (TPM 2.0, full-disk encryption, OS version gates) may restrict legacy or unmanaged hardware.
- Pricing, free-tier limits, and company revenue/valuation figures reflect latest public disclosures and market benchmarks (FY2025–2026) and may vary by region, contract term, or volume discounts.

---

<p align="center">
  <strong>Made for security engineers, IT administrators, homelab operators, and developers building endpoint-level Zero Trust access without vendor lock-in.</strong><br/>
  <em>Let's make device clients more open, auditable, and self-hostable.</em>
</p>
