<div align="center">

# AixDash SecGate

**An innovative, self-hosted way to secure websites and web apps through 3 independent layers of security — built for the community.**

![Status](https://img.shields.io/badge/status-in%20development-blue?style=flat-square)
![Architecture](https://img.shields.io/badge/security-3%20independent%20layers-brightgreen?style=flat-square)
![Hosting](https://img.shields.io/badge/deployment-self--hosted%20first-informational?style=flat-square)
![License](https://img.shields.io/badge/edition-community-orange?style=flat-square)

</div>

---

## Why Another Way to Secure Websites?

Traditional website security relies on exposing a public login page or a single gateway to the entire internet. If credentials leak, a session is hijacked, or a single perimeter rule fails, the application behind it is exposed.

**AixDash SecGate** eliminates the public attack surface altogether. Access to a protected website requires clearing **three independent layers of security** — designed to be **self-hosted** on your own infrastructure and **free for the community**.

---

## The 3-Layer Security Architecture

Every request must satisfy all three layers in order. Failing any single layer stops access immediately and logs an alert.

```mermaid
flowchart LR
    U[User + Device] --> L1

    subgraph Pipeline["3 Independent Security Layers"]
        direction LR
        L1["Layer 1<br/>Private Access Perimeter<br/>No public exposure"] --> L2["Layer 2<br/>Identity & Device Binding<br/>Account must own device"]
        L2 --> L3["Layer 3<br/>Per-Domain Policy Gate<br/>Explicit approval & audit"]
    end

    L1 -.->|Not on private perimeter| B1[(Invisible / Dropped)]
    L2 -.->|Unrecognized or unbound device| B2[(Blocked + Alert)]
    L3 -.->|Domain not approved| B3[(Denied + Logged)]
    L3 -->|Verified Request| W[Protected Website]
```

| Layer | Security Guarantee | What It Stops |
| :--- | :--- | :--- |
| **Layer 1 — Private Perimeter** | Protected websites are never exposed directly to the public internet | Automated scanners, brute-force attacks, public exploit probes |
| **Layer 2 — Identity + Device Binding** | Every session verifies both who the user is and that their account owns the exact device | Phished credentials, stolen passwords, session replay from unknown machines |
| **Layer 3 — Per-Domain Authorization** | Access is granted per website/domain with explicit approval and real-time alerting | Lateral movement, over-privileged accounts, silent unauthorized access |

---

## Request Verification Flow

Even if an attacker obtains valid login credentials, access fails unless the request comes from an approved device bound to that exact account and authorized for that specific website.

```mermaid
sequenceDiagram
    autonumber
    participant Client as User & Device
    participant L1 as Layer 1: Private Perimeter
    participant L2 as Layer 2: Identity & Device Check
    participant L3 as Layer 3: Domain Policy & Audit
    participant Site as Protected Website

    Client->>L1: Encrypted connection attempt
    L1->>L2: Verified network peer
    L2->>L2: Confirm user identity owns this device
    alt Device not owned by account
        L2-->>Client: Access Denied (security alert recorded)
    else Identity & device verified
        L2->>L3: Forward verified context + target domain
        L3->>L3: Check per-domain approval policy
        alt Domain not approved
            L3-->>Client: Access Denied (event logged)
        else Approved
            L3->>Site: Scoped request forwarded
            Site-->>Client: Response
        end
    end
```

---

## Device & Access Lifecycle

Access is never implicit or permanent. Devices and domain permissions move through explicit, auditable states.

```mermaid
stateDiagram-v2
    [*] --> Enrolled: User registers device
    Enrolled --> Verified: Account ownership confirmed
    Verified --> DomainPending: Requests website access
    DomainPending --> Active: Admin approves domain
    Active --> Alerted: Mismatch or policy violation
    Active --> Revoked: Instant access revocation
    Alerted --> Revoked: Admin revokes device or domain
    Revoked --> [*]
```

---

## Threat Model Coverage

| Attack Scenario | Single Login Page | Traditional VPN | AixDash SecGate (3 Layers) |
| :--- | :---: | :---: | :---: |
| Public internet port & vulnerability scanning | Exposed | Partially mitigated | Blocked at Layer 1 |
| Stolen username & password from another device | Vulnerable | Vulnerable without device binding | Blocked at Layer 2 |
| Compromised user accessing unrelated internal sites | Vulnerable | Often wide network access | Blocked at Layer 3 |
| Real-time visibility into denied access attempts | Limited | Fragmented logs | Built-in per-domain audit & alerts |
| Full self-hosted community ownership | Varies | Varies | Core design principle |

---

## Cross-Platform Access (Planned Coverage)

```mermaid
flowchart TB
    Core["Self-Hosted 3-Layer Core<br/>(Community Edition)"]

    Core --> Web["Protected Websites & Internal Apps"]
    Core --> Desktop["Desktop Clients<br/>Linux · Windows · macOS"]
    Core --> Mobile["Mobile Clients<br/>Android · iOS"]
    Core --> Admin["Admin Console<br/>Approvals · Devices · Alerts"]
```

---

## Self-Hosted & Community First

- **No vendor lock-in** — run the entire 3-layer stack on your own server.
- **Full security included** — core security layers are never paywalled behind enterprise tiers.
- **EU-ready privacy posture** — your traffic, identities, and logs never leave your infrastructure.
- **Simple operator workflow** — approve devices and domains from one place with clear audit visibility.

---

## Release Stages

```mermaid
flowchart LR
    S1["Stage 1<br/>Open-Source Core &<br/>Self-Hosted Release"] --> S2["Stage 2<br/>Guided Self-Host Setup &<br/>Early Community Partners"]
    S2 --> S3["Stage 3<br/>Multi-Platform Clients<br/>Desktop & Mobile"]
    S3 --> S4["Stage 4<br/>Optional Managed Cloud &<br/>Enterprise Extensions"]
```

- [x] 3-layer security model & end-to-end architecture
- [ ] First public community self-hosted release
- [ ] Guided deployment & operator documentation
- [ ] Desktop & mobile client releases
- [ ] Public benchmark suite & security hardening guides

---

## Follow Along

Star or watch this repository to get notified when the first community release goes live.
