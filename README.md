<p align="center">
  <img src="assets/hero-banner.svg" width="100%" alt="Kaarthikeyen G — Cybersecurity Engineer and Founder of CYPHITE™. Security engineering, offensive security, web and API security, and AI security. Bengaluru, India.">
</p>

<p align="center">
  <img src="assets/typing-headline.svg" width="84%" alt="Security Engineering · Offensive Security · Web & API Security | AI-Powered Security Systems with Human-in-the-Loop Control | Founder of CYPHITE™">
</p>

<p align="center">
  <a href="https://cyphite.com"><img src="assets/badge-website.svg" height="30" alt="cyphite.com"></a>&nbsp;
  <a href="https://ai.cyphite.com"><img src="assets/badge-ai.svg" height="30" alt="ai.cyphite.com"></a>&nbsp;
  <a href="mailto:contact@cyphite.com"><img src="assets/badge-email.svg" height="30" alt="contact@cyphite.com"></a>&nbsp;
  <img src="assets/badge-location.svg" height="30" alt="Bengaluru, India">
</p>

<p align="center">
  I approach security from both sides: offensive testing shows me where real systems break, and engineering turns those findings into tools teams can run. I use AI where it measurably helps, with a person accountable for every decision it touches.
</p>

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="">
</p>

## About

- **Builder first:** Focused on practical security engineering, application security, and offensive testing rather than tool checklists.
- **Founder & practitioner:** Founder of [CYPHITE™](https://cyphite.com) (since Nov 2025) and former Information Security Intern at **Angel One** (Mar – Dec 2026).
- **Academic base:** M.Sc. Cybersecurity at REVA RACE, Bengaluru (2025–2027, in progress); B.Sc. Cybersecurity, REVA University.

## Expertise & Stack

| Domain | Focus & Engineering Stack |
|---|---|
| **Offensive & AppSec** | VAPT · Web & API security · Threat modelling · Burp Suite · Nmap · Wireshark · Kali Linux · Semgrep |
| **Security Engineering** | Python · TypeScript · C · C++ · FastAPI · React · Next.js · PostgreSQL · Docker · Cloudflare Workers & D1 |
| **AI & Agentic Security** | LLM routing & retrieval · Source-grounded assistants · Prompt/tool safety · Human-in-the-loop workflows · Ollama & cloud model APIs |
| **Automation & Recon** | Python automation · Playwright · Exposure discovery & validation · Scheduled read-only API collectors |
| **GRC & Frameworks** | OWASP Top 10 & API Top 10 · MITRE ATT&CK · ISO 27001 · SOC 2 · NIST CSF · DPDP Act · SEBI CSCRF · CERT-In directions |

## Featured Work

> **Disclosure:** AEGIS and OneView are proprietary CYPHITE™ products. Their linked repositories are documentation-and-screenshot showcases built on fictional demo data, with no source code exposed.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/KaarthikeyenG/cyphite-aegis"><img src="https://raw.githubusercontent.com/KaarthikeyenG/cyphite-aegis/main/docs/screenshots/unified-dashboard.png" width="100%" alt="CYPHITE AEGIS unified dashboard running on synthetic demo data"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/KaarthikeyenG/cyphite-oneview"><img src="https://raw.githubusercontent.com/KaarthikeyenG/cyphite-oneview/main/docs/screenshots/overview.png" width="100%" alt="CYPHITE OneView overview running on synthetic demo data"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/KaarthikeyenG/cyphite-aegis">CYPHITE AEGIS</a></b> · <i>Built · Proprietary Showcase</i><br><br>
      <b>Problem:</b> Security teams juggle a dozen point consoles and spend every week manually reconciling findings.<br><br>
      <b>Design:</b> Twelve modules spanning GRC, AppSec (code, mobile SAST/DAST, threat modelling), and authorised exposure management — feeding a single de-duplicated queue with owner, severity, and SLA. AI drafts and triages; analysts approve decisions.<br><br>
      <b>Stack:</b> Python · FastAPI · SQLAlchemy · React · Vite · Semgrep · Playwright · Docker · LLM APIs
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/KaarthikeyenG/cyphite-oneview">CYPHITE OneView</a></b> · <i>Built · Proprietary Showcase</i><br><br>
      <b>Problem:</b> Executive posture decks are compiled by hand, leaving figures untraceable during audits.<br><br>
      <b>Design:</b> Single-container CISO command centre pulling read-only scheduled snapshots across GRC, privacy, cyber defence, assurance, and IT security. Every metric stores its source and timestamp; unavailable connectors report a reason, never a misleading zero.<br><br>
      <b>Stack:</b> Python · FastAPI · PostgreSQL · React · TypeScript · Vite · Docker
    </td>
  </tr>
</table>

**CYPHITE Web Platform** · [`cyphite.com`](https://cyphite.com) · *Live Production*  
Six sites served from two Next.js applications on Cloudflare Workers and D1 — unified design system, theme, and session. Security controls include email-code authentication, rate-limited phone OTP enquiries, and a private admin console behind Cloudflare Access.  
*Stack:* TypeScript · Next.js · React · Tailwind CSS · Cloudflare Workers & D1

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="">
</p>

## CYPHITE™

<p>
  <a href="https://cyphite.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/cyphite-lockup-dark.png">
      <img src="assets/cyphite-lockup-light.png" width="280" alt="CYPHITE™ — Innovate · Educate · Secure">
    </picture>
  </a>
</p>

An independent, security-first technology company I founded in Bengaluru in November 2025 (**Innovate · Educate · Secure**). CYPHITE builds security software, delivers assessments and compliance readiness, integrates AI responsibly, and runs hands-on training.

### Product Ecosystem & Architecture

**Architectural principle:** **Lexa** is shared AI intelligence infrastructure. **AEGIS**, **OneView**, and **Lexa AI** remain separate products with isolated interfaces, contexts, permissions, and tool surfaces — never merged into one monolith.

<p align="center">
  <img src="assets/ecosystem.svg" width="100%" alt="CYPHITE ecosystem architecture diagram showing AEGIS, OneView, and Lexa AI operating as isolated products above the shared Lexa AI intelligence layer">
</p>

| Product | Responsibility | Status |
|---|---|---|
| **[AEGIS](https://github.com/KaarthikeyenG/cyphite-aegis)** | Application security, third-party risk, and exposure management with human-approved workflows | Built · demo on request |
| **[OneView](https://github.com/KaarthikeyenG/cyphite-oneview)** | Centralised security programme visibility with source and timestamp provenance on every metric | Built · demo on request |
| **[Lexa AI](https://ai.cyphite.com)** | Public source-grounded AI experience backed by Lexa | Live web |
| **Lexa** | Shared AI layer: model routing, context retrieval, orchestration, tool adapters, tenant isolation, permission-aware execution | Core infrastructure |

**Also at CYPHITE:** [VAPT, ISO 27001 & DPDP readiness](https://cyphite.com/solutions) · [Hands-on training](https://learn.cyphite.com) · [Security guidance](https://news.cyphite.com) · [Web engineering](https://websites.cyphite.com)

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="">
</p>

## Experience

**Information Security Intern — Angel One** · *Mar 2026 – 10 Dec 2026*  
- Supported Governance, Risk, and Compliance (GRC) work aligned with **ISO 27001** and India's **DPDP Act**.
- Contributed to security awareness initiatives, including **KnowBe4** phishing simulations and campaign analysis.
- Worked on internal security automation initiatives, structured documentation, and knowledge transfer.

*(All work described at high level without disclosing confidential or internal information.)*

## Credentials, Education & Impact

| Category | Details |
|---|---|
| **Certifications** | **eJPTv2** (completed) · **OSCP** (in progress) |
| **Education** | **M.Sc. Cybersecurity** — REVA RACE, Bengaluru (2025–2027, in progress)<br>**B.Sc. Cybersecurity** — REVA University |
| **Training Impact** | Experience training **7,000+ students** in cybersecurity |

## Security Research & Write-ups

Practical security advisories and engineering guidance are published through **[CYPHITE News](https://news.cyphite.com)**. Standalone technical write-ups and public research repositories will be linked here as they are released.

## Currently Working On

- Expanding the **CYPHITE™** product ecosystem while keeping strict isolation boundaries around **Lexa**.
- Preparing for **OSCP** and completing **M.Sc. Cybersecurity** coursework and research.
- Shipping practical, reproducible security engineering work and documentation.

## GitHub Activity

Most active engineering work currently lives in private repositories; public showcase repositories carry documentation and demo screenshots only. Rather than displaying empty third-party stat cards, the live contribution graph directly below reflects real GitHub activity as it happens.

## Contact

For security assessments, product walkthroughs, or engineering collaboration:  
**[contact@cyphite.com](mailto:contact@cyphite.com)** · [cyphite.com/contact](https://cyphite.com/contact) · [cyphite.com](https://cyphite.com)

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="INNOVATE · EDUCATE · SECURE — Kaarthikeyen G, Founder, CYPHITE™, Bengaluru, India">
</p>
