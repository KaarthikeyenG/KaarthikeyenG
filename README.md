<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Kaarthikeyen G. Security engineering, offensive security and application security. Founder of CYPHITE. Bengaluru, India.">
</p>

<p align="center">
  <b>I find where systems fail, then build what keeps them secure.</b><br>
  Security engineering · Offensive security · Web &amp; API security · Founder of <a href="https://cyphite.com">CYPHITE</a>
</p>

<p align="center">
  <a href="https://cyphite.com"><img src="https://img.shields.io/badge/cyphite.com-0d1117?style=flat-square&logo=googlechrome&logoColor=38bdf8" alt="Website: cyphite.com"></a>
  <a href="mailto:contact@cyphite.com"><img src="https://img.shields.io/badge/contact@cyphite.com-0d1117?style=flat-square&logo=maildotru&logoColor=38bdf8" alt="Email: contact@cyphite.com"></a>
  <img src="https://img.shields.io/badge/Bengaluru,_India-0d1117?style=flat-square&logo=googlemaps&logoColor=38bdf8" alt="Location: Bengaluru, India">
</p>

## At a glance

<table>
  <tr><td><b>Focus</b></td><td>VAPT · web and API security · application security · security automation</td></tr>
  <tr><td><b>Now</b></td><td>Founder, <a href="https://cyphite.com">CYPHITE</a> (since Nov 2025): security products, services and training</td></tr>
  <tr><td><b>Experience</b></td><td>Information Security Intern, Angel One (Mar–Dec 2026)</td></tr>
  <tr><td><b>Education</b></td><td>M.Sc. Cyber Security, REVA University (REVA RACE), 2025–2027, in progress<br>B.Sc. Cybersecurity, REVA University</td></tr>
  <tr><td><b>Certifications</b></td><td>eJPTv2 · working towards OSCP</td></tr>
</table>

I approach security from both sides. Testing teaches me how real systems break; engineering is how I turn that into tools a team can actually run. I use AI where it measurably helps, and I keep a person in charge of every decision it touches.

## CYPHITE

<p>
  <a href="https://cyphite.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/cyphite-lockup-dark.png">
      <img src="assets/cyphite-lockup-light.png" width="300" alt="CYPHITE: Innovate · Educate · Secure">
    </picture>
  </a>
</p>

A security-first technology company I founded in Bengaluru in 2025. It builds security software, runs security assessments and compliance programmes, brings AI into everyday work, and trains teams.

```mermaid
flowchart LR
    A["AEGIS<br/>finds and fixes"]
    O["OneView<br/>sees the whole programme"]
    L["Lexa<br/>AI inside each product"]
    D["ai.cyphite.com<br/>try Lexa"]
    A --- L
    O --- L
    L -.- D
```

| Product | Role | Status |
|---|---|---|
| **[AEGIS](https://github.com/Krypt0Hunter/cyphite-aegis)** | Application security, third-party risk and exposure management | Built · demo on request |
| **[OneView](https://github.com/Krypt0Hunter/cyphite-oneview)** | The whole security programme in one view, every number traceable | Built · demo on request |
| **[Lexa](https://ai.cyphite.com)** | The AI assistant inside both. It works only with what each product holds, cites its sources, and leaves every change to a person | In both products |

Lexa runs on the model an organisation chooses: Anthropic, OpenAI-compatible APIs, Google Vertex AI, or a self-hosted model through Ollama, so the data can stay in its own network.

**Also at CYPHITE:** [VAPT, ISO 27001 and DPDP Act readiness](https://cyphite.com/solutions) · [hands-on training](https://learn.cyphite.com) · [security guidance](https://news.cyphite.com) · [websites and web apps](https://websites.cyphite.com)

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Krypt0Hunter/cyphite-aegis"><img src="https://raw.githubusercontent.com/Krypt0Hunter/cyphite-aegis/main/docs/screenshots/unified-dashboard.png" width="100%" alt="CYPHITE AEGIS unified dashboard with demo data"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Krypt0Hunter/cyphite-oneview"><img src="https://raw.githubusercontent.com/Krypt0Hunter/cyphite-oneview/main/docs/screenshots/overview.png" width="100%" alt="CYPHITE OneView overview with demo data"></a>
    </td>
  </tr>
</table>

**[CYPHITE AEGIS](https://github.com/Krypt0Hunter/cyphite-aegis)**: application security, third-party risk and exposure management in one platform
- **Problem:** security teams run a dozen point tools and spend their week reconciling the results.
- **What it does:** twelve modules, from code scanning with fix pull requests to attack surface discovery and read-only attack simulation mapped to MITRE ATT&CK and OWASP, all feeding one de-duplicated findings queue.
- **Stack:** Python, FastAPI, SQLAlchemy, React, Vite, Semgrep, Playwright, LLM APIs

**[CYPHITE OneView](https://github.com/Krypt0Hunter/cyphite-oneview)**: the security command centre for CISOs
- **Problem:** posture reports get assembled by hand from many consoles, and nobody can trace the numbers when an auditor asks.
- **What it does:** reads each tool's API on a schedule, keeps the history, and shows each metric with its source and the time it was read. It shows "unavailable", never a misleading zero.
- **Stack:** Python, FastAPI, PostgreSQL, React, TypeScript, Vite, Docker

**[The CYPHITE web platform](https://cyphite.com)**: six sites, one sign-in, on Cloudflare's edge
- **What it does:** cyphite.com and five subdomains served from two Next.js apps on Cloudflare Workers, sharing one design system, theme and session.
- **Security built in:** email-code sign-in, phone-verified enquiries with rate-limited one-time codes, and a private admin console behind Cloudflare Access.
- **Stack:** TypeScript, Next.js, React, Tailwind CSS, Cloudflare Workers and D1

> AEGIS and OneView are proprietary. Their repositories are showcases: what each product does, how it works, and screenshots from demo data, with no source code.

## Toolbox

<table>
  <tr>
    <td><b>Offensive security</b></td>
    <td>
      <img src="https://img.shields.io/badge/Burp_Suite-0d1117?style=flat-square&logo=burpsuite&logoColor=FF6633" alt="Burp Suite">
      <img src="https://img.shields.io/badge/Nmap-0d1117?style=flat-square" alt="Nmap">
      <img src="https://img.shields.io/badge/Wireshark-0d1117?style=flat-square&logo=wireshark&logoColor=1679A7" alt="Wireshark">
      <img src="https://img.shields.io/badge/Kali_Linux-0d1117?style=flat-square&logo=kalilinux&logoColor=557C94" alt="Kali Linux">
      <img src="https://img.shields.io/badge/Linux-0d1117?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux">
    </td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=3776AB" alt="Python">
      <img src="https://img.shields.io/badge/TypeScript-0d1117?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript">
      <img src="https://img.shields.io/badge/C-0d1117?style=flat-square&logo=c&logoColor=A8B9CC" alt="C">
      <img src="https://img.shields.io/badge/C++-0d1117?style=flat-square&logo=cplusplus&logoColor=00599C" alt="C++">
    </td>
  </tr>
  <tr>
    <td><b>Build and ship</b></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI">
      <img src="https://img.shields.io/badge/React-0d1117?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
      <img src="https://img.shields.io/badge/Next.js-0d1117?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
      <img src="https://img.shields.io/badge/PostgreSQL-0d1117?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker">
      <img src="https://img.shields.io/badge/Cloudflare-0d1117?style=flat-square&logo=cloudflare&logoColor=F38020" alt="Cloudflare">
    </td>
  </tr>
  <tr><td><b>Security automation</b></td><td>Semgrep · Playwright · LLM agents with human review</td></tr>
  <tr><td><b>Frameworks</b></td><td>OWASP Top 10 and API Security Top 10 · MITRE ATT&amp;CK · ISO 27001 · DPDP Act · CERT-In directions</td></tr>
</table>

## Get in touch

Security assessments, product demos or collaboration: **[contact@cyphite.com](mailto:contact@cyphite.com)** · [cyphite.com/contact](https://cyphite.com/contact)

<p align="center"><sub>INNOVATE · EDUCATE · SECURE</sub></p>
