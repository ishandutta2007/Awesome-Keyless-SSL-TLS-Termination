# Awesome-Keyless-SSL-TLS-Termination

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Keyless-SSL-TLS-Termination?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Keyless-SSL-TLS-Termination?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Keyless-SSL-TLS-Termination?style=flat-square&logo=github&color=red" alt="Issues"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Keyless-SSL-TLS-Termination?style=flat-square&logo=github&color=green" alt="Last Commit"/>
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

## 🎯 Top Keyless SSL/TLS Termination Ecosystem

### 📋 Curated List of SaaS Products & Open-Source GitHub Projects

*Focused on Remote Signing, HSM Key Custody & Self-Hosted Keyless Engines*

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Keyless SSL/TLS Termination** 🔐. These tools let a CDN or edge provider terminate TLS for your domain while your private key never leaves your infrastructure—the edge sends only the `CertificateVerify` signing request to a remote signer, which holds the key inside an HSM or secure key server and returns the signature.

**Examples** include Cloudflare Keyless SSL, AWS CloudHSM, Google Cloud HSM, Azure Dedicated HSM, Thales Luna HSM, Fortanix, HashiCorp Vault, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the key-server and remote-signer layers**, though the HSMs themselves are commercial hardware or cloud services. **Cloudflare's `gokeyless`** is the open-source key server that powers Keyless SSL—it runs on your infrastructure, holds private keys, and signs handshakes for Cloudflare's edge. **`keyless_tls`** (Go) implements the same pattern generically: a tunnel app handles TLS but delegates only `CertificateVerify` to a remote signer over HTTPS with mandatory mTLS. **`hsmgate`** is a small network service that holds no key material of its own and lets authenticated clients seal/open short secrets under a master key on a PKCS#11 token. The gap versus SaaS is **managed HSM infrastructure and global edge integration**—Cloudflare Keyless requires you to run the key server yourself, while AWS CloudHSM and Azure Dedicated HSM provide the hardware but you still own the key-server layer.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📊 Sector Overview & Market Dynamics

The **Keyless SSL/TLS Termination & HSM Key Custody** market is estimated at **$3.2–4.5B annually** (2024–2026), driven by regulatory mandates (FIPS 140-3, PCI-DSS, GDPR, eIDAS), zero-trust architectures, and the rise of edge computing. The sector is **moderately concentrated** at the HSM hardware layer (Thales, Entrust, Yubico dominate ~70% share) but **fragmented at the key-server/remote-signer layer** with Cloudflare, AWS, Google, Azure, Fortanix, and open-source alternatives competing. No single winner-take-all dynamic exists—enterprises typically combine cloud HSMs (for key custody) with custom or vendor key servers (for TLS termination), creating a multi-vendor ecosystem.

---

## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)
- [Support](#support)

---

## ☁️ SaaS/Hosted Platforms

| Product | Company Size (Revenue/Valuation) | Pricing (Starting Tier) | Free Tier / Trial | Description |
|---------|----------------------------------|-------------------------|-------------------|-------------|
| **[Google Cloud HSM](https://cloud.google.com/kms/docs/hsm)** | Google Cloud: **$41B+ ARR** (Alphabet: **$2.1T market cap**) | **$0.026/key version/month** (multi-tenant); **$1,000–3,000/month** per single-tenant partition | **$300 free credits** for 90 days (new GCP accounts); no permanent free tier | Cloud HSM as part of Cloud KMS—hardware-backed backend for provisioning/managing keys. Two modes: Multi-tenant (many regions) and Single-tenant (dedicated partitions, subset of regions). Apps use Cloud KMS API. HSM attestation proves key residency. Best for GCP-native teams wanting hardware-backed key custody with KMS API abstraction. |
| **[AWS CloudHSM](https://aws.amazon.com/cloudhsm/)** | AWS: **$100B+ ARR** (Amazon: **$1.9T market cap**) | **$1.45/hour** per HSM (~$1,060/month); 3-HSM minimum for HA = **~$3,180/month** | **12-month Free Tier**: 1 HSM for 750 hours/month (t2.micro equivalent); after 12 months, pay standard rates | Dedicated HSM clusters in AWS—FIPS 140-2 Level 3 validated. Keys generated/used inside HSM, never leave boundary. Cluster: 3+ HSMs recommended for durability. User mgmt: 2+ admins, quorum auth (M of N). Best for AWS-native teams needing dedicated HSM hardware—accepting cluster management overhead. |
| **[Azure Dedicated HSM](https://azure.microsoft.com/en-us/products/hardware-security-modules/)** | Azure: **$60B+ ARR** (Microsoft: **$3.1T market cap**) | **$4.85/hour** per HSM (~$3,540/month); requires ExpressRoute (~$150+/month) | **No free tier**; **$200 Azure credit** for 30 days (new accounts only); requires $5M+ annual Azure commit to qualify | Dedicated Thales Luna 7 HSMs in Azure datacenters—deployed in your VNet; Microsoft has zero crypto access. FIPS 140-2 Level 3, HIPAA, PCI-DSS, eIDAS. CLI/PowerShell only (no portal). Requires registration + $5M+ annual Azure revenue. HSM subnet delegation required. Best for enterprises with massive Azure commitment needing full HSM control. |
| **[Cloudflare Keyless SSL](https://developers.cloudflare.com/ssl/keyless-ssl/)** | Cloudflare: **$1.3B ARR** (~$35B market cap) | **Included in Enterprise plan** (~$3,000–5,000+/month); no standalone pricing | **No free tier for Keyless SSL** (requires Enterprise); **Free plan** exists for basic CDN/SSL but not Keyless; **14-day trial** for Enterprise features on request | TLS termination at Cloudflare edge with private keys on your infra. Runs `gokeyless` on your Linux servers (port 2407). Two connectivity: Public DNS or Cloudflare Tunnel (private IP). Cert upload via dashboard/API. Best for Cloudflare Enterprise customers with regulatory requirements that keys never leave their infra. |
| **[Fortanix DSM](https://www.fortanix.com/)** | Fortanix: **~$50–80M ARR** (~$500M–1B valuation) | **~$5,000–15,000/month** per cluster (contact sales); per-key pricing available | **30-day free trial** (full DSM cluster, up to 10 keys, 1M ops); **Community Edition**: free for dev/test (1 node, 100 keys, 10K ops/month) | Data Security Manager with Cloudflare Keyless SSL integration. Architecture: Cloudflare key server VM (port 2407) → Fortanix DSM cluster (port 443). Keys held in DSM; Cloudflare key server delegates signing. Best for orgs wanting HSM-backed key custody for Cloudflare Keyless without running own HSM hardware. |
| **[Thales Luna HSM](https://thalesdocs.com/)** | Thales: **€18B+ revenue** (~€25B market cap) | **$20,000–50,000+** per appliance (CapEx); Luna USB HSM 7: **~$3,000–5,000**; annual support **~15–20%** | **No free tier**; **Evaluation units** available on request (30–90 days); SmartCard-HSM dev kits **~$100–200** | HSM product line—underlying hardware for Azure Dedicated HSM (Luna 7 A790). Luna USB HSM 7: firmware 7.9.2 (Feb 2026), Client 10.9.3 (Apr 2026). FIPS 140-2/3, eIDAS, partition admin, LunaCM CLI, SDK. Best for orgs wanting on-prem/dedicated HSM hardware with full control—accepting appliance mgmt. |
| **[HashiCorp Vault](https://www.vaultproject.io/)** | HashiCorp: **~$500M ARR** (acquired by IBM, **$6.4B valuation**) | **Vault Enterprise**: **$0.025/secret/month** + **$1,200/month** base; **HSM Seal**: **$2,000+/month** | **Vault Community Edition**: **Free forever** (open source, self-hosted); **HCP Vault Free Tier**: 1 cluster, 25 secrets, 100 requests/day; **30-day Enterprise trial** | Secrets management with PKI secrets engine—not a Keyless SSL terminator but can act as remote signer/key custodian. **Never run `vault server -dev` in production** (in-memory, single key, HTTP, known root token). Listener TLS defaults on; keep key `0400` owned by `vault` user; `tls_min_version = "tls12"`. Best for teams already on Vault wanting PKI key management. |

> **Sorting**: By company size (revenue/valuation) descending. Cloud providers dominate due to scale; specialized HSM vendors follow; HashiCorp Vault included for PKI/remote-signing relevance.

---

## 🔓 Open-Source GitHub Projects

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Cloudflare gokeyless](https://github.com/cloudflare/gokeyless)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cloudflare/gokeyless?style=social&color=white)](https://github.com/cloudflare/gokeyless/stargazers) | Open-source key server for Cloudflare Keyless SSL—runs on your infra, holds private keys in memory (read on boot from `/etc/keyless/keys/`), signs TLS handshakes for Cloudflare's edge. Config: `/etc/keyless/gokeyless.yaml` with hostname, Zone ID, auth credential (API Token recommended with `Zone > SSL and Certificates > Edit` permission; Origin CA API key deprecated Sept 30, 2026). Connectivity: public DNS (port 2407) or Cloudflare Tunnel (private IP via `cloudflared`). Key distribution: keys read into memory on boot—use Salt/Puppet or mount `/etc/keyless/keys` to network location. Best for Cloudflare customers wanting official open-source key server—accepting operational ownership. |
| **[keyless_tls](https://github.com/gosuda/keyless_tls)** | [![GitHub Repo stars](https://img.shields.io/github/stars/gosuda/keyless_tls?style=social&color=white)](https://github.com/gosuda/keyless_tls/stargazers) | Keyless TLS in Go—tunnel app handles TLS handshake + traffic encryption/decryption; only `CertificateVerify` signature delegated to remote signer. Transport: HTTPS + JSON with **mandatory mTLS**. SDK: `keyless.AttachToHTTPServer` attaches remote signer as `crypto.Signer`; tunnel app keeps only public cert chain, never private key. Advanced: `NewRemoteSigner` + `NewServerTLSConfig` for manual config; supports **Encrypted ClientHello (ECH)**—tunnel app holds ECH private key, remote signer still only signs `CertificateVerify`. Best for Go developers wanting generic keyless TLS—not Cloudflare-specific. |
| **[hsmgate](https://github.com/zystem/hsmgate)** | [![GitHub Repo stars](https://img.shields.io/github/stars/zystem/hsmgate?style=social&color=white)](https://github.com/zystem/hsmgate/stargazers) | Small network service that holds **no key material of its own**—lets authenticated clients seal/open short secrets under a master key on a PKCS#11 token (HSM, smart card, or software token for tests). Purpose: a door in front of the token—who may ask, for which key, with which context, how often, what is logged. Verified: OpenBao (seal `transit` and `awskms`), `vault-kubernetes-kms`, SmartCard-HSM, mTLS. KMS-JSON face: subset of widely implemented cloud key service JSON API—`DeriveSharedSecret`, `Encrypt`, `Decrypt`, `ReEncrypt`, `GenerateDataKey`, `Sign`, `Verify`, `GenerateMac`, `VerifyMac`, `GenerateRandom`, `GetPublicKey`, `DescribeKey`. Best for teams wanting a small, auditable gate in front of HSM/smart card for sealing/opening secrets—not a full Keyless SSL server. |
| **[keyless (Go package)](https://github.com/keyless/keyless)** | [![GitHub Repo stars](https://img.shields.io/github/stars/keyless/keyless?style=social&color=white)](https://github.com/keyless/keyless/stargazers) | Keyless SSL for any IP address—Go package + server-side component allowing embedded HTTPS server on any IP (localhost, link-local) to be trusted by browsers. Works by running a DNS server resolving names like `192-168-1-1.ip.example.com` → `192.168.1.1`, and HTTPS server providing certs for `*.ip.example.com`. **Critical**: private key for wildcard cert **never leaves `keyless-server`** (Let's Encrypt ToS compliant). **Caveat**: single wildcard cert = active attacker can impersonate any server using same key; mitigation: lock API with client cert. Best for developers wanting localhost/link-local HTTPS trusted by browsers without distributing private keys. |
| **[relay-signer](https://github.com/gosuda/relay-signer)** | [![GitHub Repo stars](https://img.shields.io/github/stars/gosuda/relay-signer?style=social&color=white)](https://github.com/gosuda/relay-signer/stargazers) | Remote signer HTTPS server component of `keyless_tls`—runs the signing service that holds private keys. Standalone service for the `keyless_tls` SDK. Best for teams wanting a dedicated remote signer without the full `keyless_tls` tunnel app. |
| **[keyless SDK (gosuda)](https://github.com/gosuda/keyless)** | [![GitHub Repo stars](https://img.shields.io/github/stars/gosuda/keyless?style=social&color=white)](https://github.com/gosuda/keyless/stargazers) | SDK library portion of `keyless_tls`—usable independently for attaching remote signers to Go HTTPS servers. Best for Go developers wanting the remote-signer pattern without the full `keyless_tls` repository. |
| **[step-ca](https://github.com/smallstep/step-ca)** | [![GitHub Repo stars](https://img.shields.io/github/stars/smallstep/step-ca?style=social&color=white)](https://github.com/smallstep/step-ca/stargazers) | **Smallstep Certificate Authority**—open-source, production-ready ACME CA with SSH certificate support. Can act as a remote signer for TLS certificates via SSH Certificate API. Supports HSM integration (PKCS#11), ACME, SCEP, SSH certificates. Best for teams needing a full PKI/CA with remote signing capabilities for internal TLS. |
| **[cfssl](https://github.com/cloudflare/cfssl)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cloudflare/cfssl?style=social&color=white)](https://github.com/cloudflare/cfssl/stargazers) | **Cloudflare's PKI/TLS toolkit**—command-line tools and Go library for signing, verifying, and bundling TLS certificates. Includes `cfssl sign` for remote signing workflows. Used internally at Cloudflare for certificate issuance. Best for teams needing programmatic certificate signing/management with Go. |
| **[cert-manager](https://github.com/cert-manager/cert-manager)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers) | **Kubernetes native certificate management**—automates issuance/renewal of TLS certificates from various sources (Let's Encrypt, HashiCorp Vault, Venafi, self-signed). Supports `ExternalIssuer` for custom remote signers. Best for Kubernetes teams automating TLS at scale with remote signing backends. |
| **[vault-kubernetes-kms](https://github.com/hashicorp/vault-kubernetes-kms)** | [![GitHub Repo stars](https://img.shields.io/github/stars/hashicorp/vault-kubernetes-kms?style=social&color=white)](https://github.com/hashicorp/vault-kubernetes-kms/stargazers) | **Kubernetes KMS plugin for HashiCorp Vault**—enables envelope encryption of Kubernetes secrets using Vault as the remote KMS. Verified with `hsmgate`. Best for K8s teams using Vault for secret encryption at rest. |
| **[openbao](https://github.com/openbao/openbao)** | [![GitHub Repo stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers) | **Open-source fork of HashiCorp Vault** (community-driven, MPL-2.0)—full secrets management, PKI, transit encryption, KMS. Supports HSM seals (PKCS#11), Cloud KMS, and remote signing. Verified with `hsmgate`. Best for teams wanting a fully open-source Vault alternative with active community governance. |
| **[softHSM2](https://github.com/opendnssec/SoftHSMv2)** | [![GitHub Repo stars](https://img.shields.io/github/stars/opendnssec/SoftHSMv2?style=social&color=white)](https://github.com/opendnssec/SoftHSMv2/stargazers) | **Software HSM implementation (PKCS#11)**—emulates HSM functionality using a local cryptographic store (SQLite/file). Used for development/testing against PKCS#11 interfaces. Not for production key custody. Best for dev/test environments needing PKCS#11 interface without hardware HSM. |

> **Sorting**: By GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page. Data as of December 2026.

---

### 🏗️ Frameworks for Building Custom Systems

- **Cloudflare Keyless SSL** → **`gokeyless`**: Official open-source key server—runs on your infra, holds keys in memory, signs for Cloudflare's edge.
- **Generic Keyless TLS in Go** → **`keyless_tls`**: Delegates only `CertificateVerify` to remote signer over mTLS—tunnel app never holds private key.
- **Small gate in front of HSM/smart card** → **`hsmgate`**: Authenticated clients seal/open secrets under master key on PKCS#11 token.
- **Localhost/link-local HTTPS trusted by browsers** → **`keyless` (Go package)**: Runs DNS + HTTPS server that never distributes wildcard private key.
- **Full PKI/CA with remote signing** → **`step-ca`**: Production-ready ACME CA with HSM integration, SSH certs, SCEP.
- **Kubernetes cert automation** → **`cert-manager`**: Native K8s cert management with `ExternalIssuer` for custom remote signers.
- **Open-source Vault alternative** → **`openbao`**: Community-driven fork with HSM seals, transit encryption, KMS.

**No open-source project provides the HSM hardware itself**—AWS CloudHSM, Google Cloud HSM, Azure Dedicated HSM, and Thales Luna are commercial hardware or cloud services.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo ⭐ if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Keyless SSL vs. HSM key custody are distinct layers**: **Cloudflare Keyless SSL** and **`gokeyless`** handle TLS termination at the edge with remote signing—the key server holds private keys and signs handshakes. **AWS CloudHSM**, **Google Cloud HSM**, **Azure Dedicated HSM**, and **Thales Luna** are **HSM hardware/cloud services** that hold keys inside tamper-resistant hardware. A complete keyless deployment typically combines both: an HSM holding the key, and a key server (like `gokeyless` or `keyless_tls`) that delegates signing to the HSM or holds keys in memory.

- **Azure Dedicated HSM has strict access requirements**: Not available in Azure portal—CLI/PowerShell only; requires **registration** with Microsoft account executive and **$5M+ annual committed Azure revenue** to qualify. The HSM subnet must have delegation set to `Microsoft.HardwareSecurityModules/dedicatedHSMs`.

- **Cloudflare Origin CA API key for gokeyless stops working September 30, 2026**: Migrate to **API Token** with `Zone > SSL and Certificates > Edit` permission before the deadline.

- **`keyless` (Go package) wildcard impersonation risk**: Because it uses a single wildcard certificate for all domains, an active attacker can still impersonate any server using the same private key—mitigation is locking the API with a client certificate, which raises the bar but remains open to reverse engineering.

- **HashiCorp Vault dev mode is never for production**: `vault server -dev` runs entirely in memory, initializes and unseals itself with a single key, serves plain HTTP, and prints a known root token to the console. Never set `tls_disable = true` on a listener anything reaches.

---

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=ishandutta2007/Awesome-Keyless-SSL-TLS-Termination&type=date&legend=top-left)](https://star-history.com/#ishandutta2007/Awesome-Keyless-SSL-TLS-Termination&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 📢 **Sharing** it with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this list updated and maintained. Thank you! 🙏

---

**Made for security engineers, platform teams, and developers evaluating keyless TLS termination and HSM key custody infrastructure.** 🔐

Let's make keyless SSL choices more open, key-custody-aware, and honestly scoped.
