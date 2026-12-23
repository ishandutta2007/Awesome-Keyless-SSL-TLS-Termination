# Awesome-Keyless-SSL-TLS-Termination

# Top Keyless SSL/TLS Termination Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Remote Signing, HSM Key Custody & Self-Hosted Keyless Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Keyless SSL/TLS Termination**. These tools let a CDN or edge provider terminate TLS for your domain while your private key never leaves your infrastructure—the edge sends only the `CertificateVerify` signing request to a remote signer, which holds the key inside an HSM or secure key server and returns the signature.

**Examples** include Cloudflare Keyless SSL, AWS CloudHSM, Google Cloud HSM, Azure Dedicated HSM, Thales Luna HSM, Fortanix, HashiCorp Vault, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the key-server and remote-signer layers**, though the HSMs themselves are commercial hardware or cloud services. **Cloudflare's `gokeyless`** is the open-source key server that powers Keyless SSL—it runs on your infrastructure, holds private keys, and signs handshakes for Cloudflare's edge . **`keyless_tls`** (Go) implements the same pattern generically: a tunnel app handles TLS but delegates only `CertificateVerify` to a remote signer over HTTPS with mandatory mTLS . **`hsmgate`** is a small network service that holds no key material of its own and lets authenticated clients seal/open short secrets under a master key on a PKCS#11 token . The gap versus SaaS is **managed HSM infrastructure and global edge integration**—Cloudflare Keyless requires you to run the key server yourself, while AWS CloudHSM and Azure Dedicated HSM provide the hardware but you still own the key-server layer.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Keyless SSL](https://developers.cloudflare.com/ssl/keyless-ssl/)**  
  **TLS termination at Cloudflare's edge with private keys remaining on your infrastructure**—Cloudflare presents your certificate to browsers, then for non-resumed sessions connects to your key server to complete the handshake . **Key server deployment**: runs `gokeyless` on Linux (Ubuntu, Debian, RHEL/CentOS), populated with private keys in `/etc/keyless/keys/` (PEM/DER, `.key` extension, `400` permissions, owned by `keyless` user) . **Two connectivity options**: **Public DNS** (A/AAAA record for key server hostname, TCP port 2407 exposed) or **Cloudflare Tunnel** (private IP via `cloudflared`, no public exposure) . **Certificate upload**: requires edge certificate (SANs = site hostnames) and key server authentication certificate (SAN = key server hostname); upload via dashboard or API (`POST /zones/{zone_id}/keyless_certificates`) . **Best for**: Cloudflare customers with regulatory or policy requirements that private keys never leave their infrastructure.

- **[AWS CloudHSM](https://aws.amazon.com/cloudhsm/)**  
  **Dedicated Hardware Security Module clusters in AWS**—FIPS 140-2 Level 3 validated (non-FIPS mode also available) . **Key custody**: keys generated and used inside the HSM, never leaving the protection boundary. **Cluster architecture**: at least three HSMs recommended for durability of newly generated keys; scale clusters for peak traffic; architect for high availability . **User management**: at least two admins to prevent lockout; enable quorum authentication (M of N) for all user management operations; create multiple crypto users . **Best for**: AWS-native teams needing dedicated HSM hardware for key custody—accepting cluster management and HSM provisioning overhead.

- **[Google Cloud HSM](https://cloud.google.com/kms/docs/hsm)**  
  **Cloud HSM as part of Cloud KMS**—provides the hardware-backed backend for provisioning and managing keys protected by hardware . **Two modes**: **Multi-tenant** (keys hosted in HSM clusters serving multiple Google Cloud customers, available in many regions) and **Single-tenant** (dedicated HSM partitions cryptographically isolated from other customers, available in a subset of regions) . **Abstraction**: applications communicate through Cloud KMS API rather than directly with HSMs via PKCS#11—reducing HSM-specific code . **Attestation**: HSM attestation proves your key resides in an HSM—may be required by a CA for EV certificates . **Best for**: GCP-native teams wanting hardware-backed key custody with KMS API abstraction—accepting single-tenant regional limitations.

- **[Azure Dedicated HSM](https://azure.microsoft.com/en-us/products/hardware-security-modules/)**  
  **Dedicated Thales Luna 7 HSM appliances in Azure datacenters**—deployed directly into your private IP address space; Microsoft has **no access** to cryptographic functionality . **Customer responsibility**: full administrative and cryptographic control; you manage device configuration, upgrades, and patching . **Compliance**: FIPS 140-2 Level 3, HIPAA, PCI-DSS, eIDAS . **Critical access requirements**: **not available in Azure portal**—all interactions via CLI/PowerShell; requires **registration** with Microsoft account executive and **$5M+ annual committed Azure revenue** to qualify . **Deployment**: HSM subnet must have delegation set to `Microsoft.HardwareSecurityModules/dedicatedHSMs`; requires ExpressRoute gateway and a VM for Thales client access . **Best for**: enterprises with $5M+ Azure commitment needing dedicated HSM hardware with full control—accepting registration and CLI-only provisioning.

- **[Thales Luna HSM](https://thalesdocs.com/)**  
  **Hardware Security Module product line**—the underlying hardware for Azure Dedicated HSM (Luna 7 model A790) . **Luna USB HSM 7**: firmware 7.9.2 (February 2026), Luna HSM Client 10.9.3 (April 2026) . **Capabilities**: FIPS 140-2/3 compliance, eIDAS, partition administration, LunaCM command-line tool, SDK for application integration . **Best for**: organizations wanting on-premises or dedicated HSM hardware with full control—accepting appliance management and client software deployment.

- **[Fortanix DSM](https://www.fortanix.com/)**  
  **Data Security Manager with Cloudflare Keyless SSL integration**—validated with Fortanix DSM 4.24 and Cloudflare gokeyless 1.6.13 . **Architecture**: Cloudflare key server VM on port 2407; key server to Fortanix DSM cluster on port 443 . **Key custody**: Fortanix DSM holds the cryptographic keys—Cloudflare's key server authenticates to DSM and delegates signing . **Best for**: organizations wanting HSM-backed key custody for Cloudflare Keyless without running their own HSM hardware.

- **[HashiCorp Vault](https://www.vaultproject.io/)**  
  **Secrets management with PKI secrets engine**—not a Keyless SSL terminator itself, but can act as a remote signer or key custodian for TLS private keys. **Critical security guidance**: never run `vault server -dev` in production—it runs entirely in memory, initializes and unseals itself with a single key, serves plain HTTP, and prints a known root token . **Listener TLS**: Vault assumes TLS (`tls_disable` defaults to `false`); never set `tls_disable = true` on a listener anything reaches; keep key `0400` owned by `vault` user; `tls_min_version = "tls12"` or higher . **Best for**: teams already on Vault wanting PKI key management—not a dedicated Keyless SSL solution.

## Open-Source GitHub Projects

- **[Cloudflare gokeyless](https://github.com/cloudflare/gokeyless)**  
  **Open-source key server for Cloudflare Keyless SSL**—runs on your infrastructure, holds private keys in memory (read on boot from `/etc/keyless/keys/`), and signs TLS handshakes for Cloudflare's edge . **Configuration**: `/etc/keyless/gokeyless.yaml` with hostname, Zone ID, and authentication credential—API Token (recommended) with `Zone > SSL and Certificates > Edit` permission, or deprecated Origin CA API key (stops working September 30, 2026) . **Connectivity**: public DNS (port 2407) or Cloudflare Tunnel (private IP via `cloudflared`) . **Key distribution**: keys read into memory on boot—use Salt/Puppet or mount `/etc/keyless/keys` to a network location accessible only by key servers . **Best for**: Cloudflare customers wanting the official open-source key server for Keyless SSL—accepting operational ownership of key server and key distribution.

- **[keyless_tls](https://github.com/gosuda/keyless_tls)**  
  **Keyless TLS in Go**—tunnel app handles TLS handshake and traffic encryption/decryption; only the `CertificateVerify` signature is delegated to a remote signer . **Transport**: HTTPS + JSON with **mandatory mTLS** . **SDK usage**: `keyless.AttachToHTTPServer` attaches a remote signer as a `crypto.Signer`; tunnel app keeps only public certificate chain, never the private key . **Advanced**: `NewRemoteSigner` + `NewServerTLSConfig` for manual configuration; supports **Encrypted ClientHello (ECH)**—tunnel app holds ECH private key, remote signer still only signs `CertificateVerify` . **Best for**: Go developers wanting generic keyless TLS where any tunnel app can delegate signing to a remote signer—not Cloudflare-specific.

- **[hsmgate](https://github.com/zystem/hsmgate)**  
  **Small network service that holds no key material of its own**—lets authenticated clients seal and open short secrets under a master key on a PKCS#11 token (HSM, smart card, or software token for tests) . **Purpose**: a door in front of the token—who may ask, for which key, with which context, how often, and what is written down . **Verified**: OpenBao (seal `transit` and `awskms`), `vault-kubernetes-kms`, SmartCard-HSM, mTLS . **KMS-JSON face**: speaks a subset of a widely implemented cloud key service JSON API—`DeriveSharedSecret`, `Encrypt`, `Decrypt`, `ReEncrypt`, `GenerateDataKey`, `Sign`, `Verify`, `GenerateMac`, `VerifyMac`, `GenerateRandom`, `GetPublicKey`, `DescribeKey` . **Best for**: teams wanting a small, auditable gate in front of an HSM or smart card for sealing/opening secrets—not a full Keyless SSL server.

- **[keyless (Go package)](https://pkg.go.dev/module/keyless)**  
  **Keyless SSL for any IP address**—Go package and server-side component allowing an embedded HTTPS server on any IP (including localhost and link-local) to be trusted by browsers . **How it works**: `keyless-server` runs a DNS server resolving names like `192-168-1-1.ip.example.com` to `192.168.1.1`, and an HTTPS server providing certificates for `*.ip.example.com` . **Critical claim**: the private key for the wildcard certificate **never leaves `keyless-server`**—complying with Let's Encrypt's ToS . **Caveat**: because it uses a single wildcard certificate, an active attacker can still impersonate any server using the same private key; mitigation is locking the API with a client certificate . **Best for**: developers wanting localhost or link-local HTTPS trusted by browsers without distributing private keys—accepting wildcard certificate impersonation risk.

### Additional Strong Open-Source Options

- **`keyless` SDK (gosuda)** — The SDK library portion of `keyless_tls`—usable independently for attaching remote signers to Go HTTPS servers . **Best for**: Go developers wanting the remote-signer pattern without the full `keyless_tls` repository.
- **`relay-signer` (gosuda)** — The remote signer HTTPS server component of `keyless_tls`—runs the signing service that holds private keys . **Best for**: teams wanting a standalone remote signer for the `keyless_tls` SDK.

**Frameworks for building custom systems**: For **Cloudflare Keyless SSL**, **`gokeyless`** is the official open-source key server—runs on your infrastructure, holds keys in memory, signs for Cloudflare's edge . For **generic keyless TLS in Go**, **`keyless_tls`** delegates only `CertificateVerify` to a remote signer over mTLS—tunnel app never holds the private key . For **a small gate in front of an HSM or smart card**, **`hsmgate`** lets authenticated clients seal/open secrets under a master key on a PKCS#11 token . For **localhost/link-local HTTPS trusted by browsers**, **`keyless` (Go package)** runs a DNS + HTTPS server that never distributes the wildcard private key . **No open-source project provides the HSM hardware itself**—AWS CloudHSM, Google Cloud HSM, Azure Dedicated HSM, and Thales Luna are commercial hardware or cloud services .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Keyless SSL vs. HSM key custody are distinct layers**: **Cloudflare Keyless SSL** and **`gokeyless`** handle TLS termination at the edge with remote signing—the key server holds private keys and signs handshakes . **AWS CloudHSM**, **Google Cloud HSM**, **Azure Dedicated HSM**, and **Thales Luna** are **HSM hardware/cloud services** that hold keys inside tamper-resistant hardware . A complete keyless deployment typically combines both: an HSM holding the key, and a key server (like `gokeyless` or `keyless_tls`) that delegates signing to the HSM or holds keys in memory.
- **Azure Dedicated HSM has strict access requirements**: Not available in Azure portal—CLI/PowerShell only; requires **registration** with Microsoft account executive and **$5M+ annual committed Azure revenue** to qualify . The HSM subnet must have delegation set to `Microsoft.HardwareSecurityModules/dedicatedHSMs` .
- **Cloudflare Origin CA API key for gokeyless stops working September 30, 2026**: Migrate to **API Token** with `Zone > SSL and Certificates > Edit` permission before the deadline .
- **`keyless` (Go package) wildcard impersonation risk**: Because it uses a single wildcard certificate for all domains, an active attacker can still impersonate any server using the same private key—mitigation is locking the API with a client certificate, which raises the bar but remains open to reverse engineering .
- **HashiCorp Vault dev mode is never for production**: `vault server -dev` runs entirely in memory, initializes and unseals itself with a single key, serves plain HTTP, and prints a known root token to the console . Never set `tls_disable = true` on a listener anything reaches .

---

**Made for security engineers, platform teams, and developers evaluating keyless TLS termination and HSM key custody infrastructure.**  
Let's make keyless SSL choices more open, key-custody-aware, and honestly scoped.
