# Łukasz Budzynowski

**IT Programme Leadership • Implementation & Delivery • Vendor Management • IT Governance • Digital Transformation**

**Featured projects:** [Linux Medical Device Bridge](https://github.com/lbudzynowski/linux-medical-device-bridge) · [Mutter KMS](https://github.com/lbudzynowski/mutter-kms-connector-fix) · [ath10k QCA6174](https://github.com/lbudzynowski/ath10k-qca6174-dma-fix) · [Bhola Pulse](https://github.com/lbudzynowski/bhola-pulse) · [Codex Usage Tray](https://github.com/lbudzynowski/codex-usage-tray)

I lead IT programmes and systems from initial requirements to operational delivery, combining business and technical leadership with solution architecture, governance and security.

I have more than 20 years of experience across the full IT systems lifecycle: needs analysis, requirements, procurement and vendor selection, implementation, acceptance, maintenance, development, business continuity and oversight of production environments.

Alongside my professional work, I build independent software and automation projects using Python, Kotlin, ESP-IDF and Bash, with Linux, CI/CD, embedded devices and AI agents. My engineering approach is GitHub-first: decision, controlled implementation, CI, review, and production or physical validation.

**Warsaw, Poland · Polish · English C2**

## Open to opportunities

**Head of IT · IT Programme Manager · Technical Programme Leader · System Owner · Digital Transformation**

I am interested in roles combining accountability for IT systems and digital products with organisational transformation, governance, security and delivery.

My strength is connecting business, organisational and technical perspectives: defining the problem, designing the operating model, coordinating execution, bringing systems into production and managing their lifecycle.

## What I do

- IT strategy, governance and digital transformation;
- IT programme and project management, implementation and full systems lifecycle ownership;
- Team, stakeholder and vendor coordination, risk and change management;
- Requirements, statements of work, supplier selection criteria and public procurement documentation;
- Solution architecture, integrations, implementation, operations and continuous improvement;
- Security, business continuity, monitoring and operational readiness;
- NIS2, Polish cybersecurity legislation (KSC), WCAG, UX and application security testing;
- Independent engineering projects using Linux, Python, Bash, GTK, Kotlin, Android TV, ESP32 and automation;
- GitHub Actions, GitLab CI/CD, automated testing, release management and controlled deployments;
- Independent research and development of AI-assisted engineering workflows and controlled human–agent collaboration.

---

## Featured public software

### [Linux Medical Device Bridge](https://github.com/lbudzynowski/linux-medical-device-bridge)

Giving existing medical devices a second life on modern Linux: direct integration of the **Omron HEM-7081-IT** blood pressure monitor and the **Accu-Chek Instant 972 (mg/dL)** glucose meter, without a phone or manufacturer cloud for routine transfers.

The project identified a channel-mode comparison defect in BlueZ 5.85 HDP and developed a two-comparison correction that restored data transfer from the legacy Omron monitor. An independent BLE receiver uses the standard Glucose Service and controlled connection handling. Both pipelines store data locally first, with optional Google Sheets export using restricted authorisation.

**Physical validation:** fresh routine transfers from both devices were confirmed in December 2026 in the reference production deployment. The patched BlueZ component was also installed and tested on a second computer, as confirmed by the project owner. Public documentation includes architecture and sequence diagrams, IEEE 11073 SFLOAT bit layout and the historical alternative SPP investigation. The generalised source, installation guide and tests are available in [**v0.1.0-preview**](https://github.com/lbudzynowski/linux-medical-device-bridge/releases/tag/v0.1.0-preview). Independent offline validation and public CI passed (Omron session scenario, 6 exporter tests, 16 Accu-Chek tests and 20 BlueZ checks before/after the patch). Clean-host installation of the complete public preview remains unverified. Interoperability validation is not clinical validation.

**Technology:** Linux · BlueZ · Bluetooth Classic HDP · BLE/GATT · IEEE 11073 · Python · D-Bus · systemd · OAuth 2.0

<p align="center">
  <a href="https://github.com/lbudzynowski/linux-medical-device-bridge"><img src="https://raw.githubusercontent.com/lbudzynowski/linux-medical-device-bridge/main/docs/architecture.svg" alt="Linux Medical Device Bridge — two independent data pipelines, local CSV and optional Google Sheets export." width="95%"></a>
</p>

[![Documentation](https://img.shields.io/badge/docs-EN%20%2F%20PL-blue)](https://github.com/lbudzynowski/linux-medical-device-bridge)
[![Hardware interoperability](https://img.shields.io/badge/device%20interoperability-verified-238636)](https://github.com/lbudzynowski/linux-medical-device-bridge/blob/main/docs/protocols.md)
[![Source preview](https://img.shields.io/badge/release-v0.1.0--preview-orange)](https://github.com/lbudzynowski/linux-medical-device-bridge/releases/tag/v0.1.0-preview)
[![CI](https://github.com/lbudzynowski/linux-medical-device-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/lbudzynowski/linux-medical-device-bridge/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20GPL--2.0--or--later-blue)](https://github.com/lbudzynowski/linux-medical-device-bridge/blob/main/LICENSES/PROVENANCE.md)

### [Mutter KMS connector lifetime](https://github.com/lbudzynowski/mutter-kms-connector-fix)

Reproduction and adaptation of Peter Uithoven's connector-reference lifetime fix to Mutter 51.0 on Ubuntu 26.10, addressing a GNOME Wayland compositor assertion observed around external DisplayPort connector changes.

The local adaptation transfers reference ownership to the KMS implementation task. Independent isolated CI verified the exact Ubuntu source, passed **286 tests with zero failures**, and completed a successful four-package installation and rollback exercise in a container. No matching compositor abort recurred in the recorded reconnect and suspend/resume test windows on the reference laptop. Long-suspend display wake and USB-C UCSI errors remain unresolved; the exact physical MST scenario and graphical-session rollback are not independently validated.

**Technology:** C · GNOME Mutter · Wayland · DRM/KMS · Meson · Debian packaging · GitHub Actions

[Public research follow-up — Ubuntu LP #2170900](https://bugs.launchpad.net/ubuntu/+source/mutter/+bug/2170900/comments/2) · [Reproduction and evidence](https://github.com/lbudzynowski/mutter-kms-connector-fix)

### [ath10k QCA6174 isolated DMA experiment](https://github.com/lbudzynowski/ath10k-qca6174-dma-fix)

Linux wireless driver investigation of Intel IOMMU write-protection faults associated with protected management-frame transmission on a Qualcomm Atheros QCA6174 adapter. DMA tracing and controlled negative experiments correlated the fault with the IOVA page of a transmit mapping before completion or unmap.

A narrowly scoped isolated-page DMA workaround retained WPA3 / PMF and enabled IOMMU translation. Repeated reconnect tests in strict and default queued-invalidation modes and the same-host follow-up showed no matching DMAR fault during the recorded windows. A peer-statistics timeout remains. Independent isolated CI verified compilation and on-disk rollback, including injected file-operation failures; working-network rollback on hardware and safe DMA quiescence during reset remain open.

**Technology:** C · Linux kernel modules · ath10k · DMA/IOMMU · ftrace · WPA3/PMF · GitHub Actions

[Public research follow-up — linux-wireless / ath10k](https://lore.kernel.org/all/CALmxZEMKtR-A467EU2dzYODt7hkij4Sd2t0Z8En=LsJZFsoedQ@mail.gmail.com/) · [Reproduction and evidence](https://github.com/lbudzynowski/ath10k-qca6174-dma-fix)

> Both projects are experimental downstream research, with version-specific reproduction instructions, independent isolated-build review, evidence and rollback documentation. Neither is an accepted upstream fix or an installation recommendation for other systems.

### [Codex Usage Tray](https://github.com/lbudzynowski/codex-usage-tray)

An Ubuntu GNOME tray indicator displaying OpenAI Codex usage limits and integrating local Codex functionality with the Linux desktop.

Release **v0.2.1** includes a Python/GTK application, a `codex app-server` client, Codex Remote Control, controlled sleep inhibition while connected, unit tests, GitHub Actions and an installable `.deb` package.

The application does not read authentication files or tokens: authentication remains managed by Codex. Short-lived pairing information is neither persisted nor logged.

[![Latest release](https://img.shields.io/github/v/release/lbudzynowski/codex-usage-tray)](https://github.com/lbudzynowski/codex-usage-tray/releases/latest)
[![Tests](https://github.com/lbudzynowski/codex-usage-tray/actions/workflows/tests.yml/badge.svg)](https://github.com/lbudzynowski/codex-usage-tray/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/lbudzynowski/codex-usage-tray/blob/main/LICENSE)

### [Bhola Pulse](https://github.com/lbudzynowski/bhola-pulse)

An animated system telemetry dashboard for Ubuntu GNOME on Wayland/XWayland.

A single long-running Python process provides an atomic cache shared by Conky instances. The project monitors CPU, RAM, temperatures, storage, power, network, firewall and local services, deliberately limiting and sanitising the collected data.

Two independent styles are available: the graphical **LARGE SHARP** and the terminal-inspired **NERD MODE**. The project includes a tested `.deb` package, XDG-compatible configuration, Python/Bash tests, SHA-256 verification, GitHub Actions and distribution through an Ubuntu PPA.

[![Latest release](https://img.shields.io/github/v/release/lbudzynowski/bhola-pulse)](https://github.com/lbudzynowski/bhola-pulse/releases/latest)
[![CI](https://github.com/lbudzynowski/bhola-pulse/actions/workflows/ci.yml/badge.svg)](https://github.com/lbudzynowski/bhola-pulse/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/lbudzynowski/bhola-pulse/blob/main/LICENSE)
[![Ubuntu PPA](https://img.shields.io/badge/PPA-lbudzynowski%2Fapps-E95420?logo=ubuntu&logoColor=white)](https://launchpad.net/~lbudzynowski/+archive/ubuntu/apps)

> **Ubuntu 26.04 compatibility:** The published Bhola Pulse v0.1.2 package may fail to draw the dashboard with Conky 1.22.2. A successful `--check` does not verify that the dashboard renders. See the [compatibility guide](https://github.com/lbudzynowski/bhola-pulse/blob/main/docs/hardware-and-optional-integrations.md) before installing via the PPA.

```bash
sudo add-apt-repository ppa:lbudzynowski/apps
sudo apt update
sudo apt install bhola-pulse
```

<table>
  <tr>
    <td width="49%">
      <a href="https://github.com/lbudzynowski/bhola-pulse/blob/main/docs/images/large-sharp.png"><img src="https://raw.githubusercontent.com/lbudzynowski/bhola-pulse/main/docs/images/large-sharp.png" alt="Bhola Pulse LARGE SHARP" width="100%"></a><br>
      <sub><strong>LARGE SHARP</strong> — graphical telemetry dashboard.</sub>
    </td>
    <td width="49%">
      <a href="https://github.com/lbudzynowski/bhola-pulse/blob/main/docs/images/nerd-mode.png"><img src="https://raw.githubusercontent.com/lbudzynowski/bhola-pulse/main/docs/images/nerd-mode.png" alt="Bhola Pulse NERD MODE" width="100%"></a><br>
      <sub><strong>NERD MODE</strong> — terminal/BBS-inspired view.</sub>
    </td>
  </tr>
</table>

---

## Selected product & engineering work

### Storytel TV Player

An unofficial Android TV / Google TV audiobook client for Storytel, developed and physically tested on a Sony Bravia television.

The application supports a real account and library, remote-control navigation, native playback through AndroidX Media3 / ExoPlayer, seeking and bidirectional playback-position synchronisation with Storytel.

Session material is protected using AES-256-GCM with a key in Android Keystore; cleartext HTTP and application data backup are disabled. The project has undergone security hardening, Android lint, tests, GitHub Actions and persistent release signing. A signed beta was physically installed and verified on Sony Bravia.

**Technology:** Kotlin · Jetpack Compose for TV · Media3 / ExoPlayer · Android Keystore · GitHub Actions

### E-Paper Calendar Dashboard

A compact ESP32-S3 device with a 3.97-inch e-paper panel, designed as a standalone, low-power Google Calendar dashboard.

The physically validated prototype includes Wi-Fi configuration stored in NVS, NTP time synchronisation, certificate-verified HTTPS calendar retrieval, a bounded JSON contract, UTF-8 rendering with Polish characters, and secure dual-slot OTA.

OTA validates project identity, version, image size and SHA-256, writes updates to the inactive slot and uses bootloader rollback if the candidate fails to boot successfully.

<p align="center">
  <a href="assets/epaper-calendar-dashboard/live-calendar-battery-redacted.webp">
    <img src="assets/epaper-calendar-dashboard/live-calendar-battery-redacted.webp" alt="Live Google Calendar dashboard on the physical e-paper prototype. Selected details have been redacted." width="52%">
  </a>
</p>

[Full project history and hardware gallery →](projects/epaper-calendar-dashboard.md)

### Note20 Edge Vision

Repurposing a Samsung Galaxy Note20 Ultra 5G as a local AI vision node. Stock Android retained access to the camera, ISP and codecs, while the intensive processing pipeline ran directly on the phone in Termux.

Final pipeline: H.264 camera → go2rtc → FFmpeg → persistent ncnn / MobileNet-SSD → smart motion gating → hardware H.264 encoding via Android MediaCodec → output RTSP. For the selected ROI, the system operated at **10 FPS**, while a cache of known objects reduced unnecessary AI inference for static scenes.

In tests using real camera footage, MobileNet-SSD recognised **people, cars and a dog**, both by day and at night. Coloured boxes distinguished new or unstable objects, recognised stationary objects and motion crossing the region of a known detection. Observed end-to-end latency was assessed as negligible for the intended use.

<table>
  <tr>
    <td width="49%">
      <a href="assets/note20-edge-vision/note20-edge-day.webp"><img src="assets/note20-edge-vision/note20-edge-day.webp" alt="Note20 Edge Vision — daytime detection and tracking test" width="100%"></a><br>
      <sub><strong>Day</strong> — real-time detection and tracking on a physical Note20.</sub>
    </td>
    <td width="49%">
      <a href="assets/note20-edge-vision/note20-edge-cow.webp"><img src="assets/note20-edge-vision/note20-edge-cow.webp" alt="Note20 Edge Vision — nighttime false positive cow 25.0%" width="100%"></a><br>
      <sub><strong>Night</strong> — false positive example: <code>cow 25.0%</code>.</sub>
    </td>
  </tr>
</table>

https://github.com/user-attachments/assets/7f4532e3-7486-43b1-8808-8ede7f5f9818

**Technology:** Android · Termux · C++ · ncnn · MobileNet-SSD · FFmpeg · MediaCodec · go2rtc · RTSP

### QR-Audio

An experimental system for storing audio directly in one or more QR codes, without downloading audio from the Internet during playback.

The Android client uses CameraX and an on-device ML Kit model to scan multiple parts in any order. Data is reassembled, verified using CRC32 and played locally.

The project developed its own QRA1 format, QR generator, binary protocol, multipart assembly and binary QRA1 scanning and playback.

**Technology:** Android · CameraX · ML Kit · binary protocol · CRC32 · offline operation

### Yeti Smart Tag

An NFC identification system for dogs, linked to a mobile contact profile.

The project includes a physical NTAG213 tag, OpenSCAD models and 3D printing, a responsive web profile, a multi-profile generator, a private local Python/SQLite CRM and a controlled publication process with data validation.

When a finder deliberately uses **Share location**, the profile can obtain the phone's location, let the finder select a carer, and initiate an SMS notification containing the finder's location. This flow was verified on a real phone: an SMS arrived after using the feature; simply opening a profile does not send a message.

An alternative tag solution using SMS as an additional notification channel is also being tested.

The architecture separates public code, templates and demonstration data from actual owner and pet information. The project is also a practical laboratory for privacy, secure deployment and service integration.

---

## How I work with AI

I do not treat AI as an unsupervised code generator. In my independent projects, I design the entire human–agent collaboration process, separating planning, decisions, execution and validation, with autonomy limited to clearly defined boundaries.

In practice, that means GitHub as the source of truth for code, small reversible changes, CI, diff review, exact-SHA validation, isolated execution environments and explicit gates before production, destructive or physical-effect operations.

### Continuity Bridge and conversation archiving

Continuity Bridge is a private system for maintaining long-term continuity in human–AI collaboration. It separates curated knowledge from full source archives and supports multiple projects across conversations without copying everything into a single prompt.

The current full-archive method **does not rely on the DOM**. The full visible conversation branch is represented as a canonical `conversation.json`, with original files stored in separate asset directories. A SHA-256 manifest and ZIP package are created, uploaded to Google Drive, read back and checked for integrity. A terminal seal closes the archive so that later messages cannot alter the content already accepted as complete.

### Muza / MUSE-01

A modular personal AI assistant project: currently an Ubuntu desktop application, with a small 3D-printed physical robot as the longer-term goal.

The working Muza Desktop prototype uses Python, GTK 4 and a portable application core. API, microphone, camera and audio integrations are not yet claimed as working features of this prototype.

A separate isolated self-hosted runner on a mini-PC runs Python/GTK tests and checks execution boundaries without access to unnecessary host resources. The project deliberately separates public code from private data and resources.

---

## Governance & Digital Transformation

### NIS2 / KSC programme

An organisational readiness initiative for NIS2 and Polish KSC requirements, designed as a full transformation programme rather than a single compliance audit.

The scope includes legal and gap analysis, governance and RACI, programme structure, risk, asset and evidence registers, team and responsibility planning, budget, schedule, operational readiness, incident handling and required cooperation channels.

Organisational details and working materials remain private.

### IT Systems — Case Studies

In my professional work, I have developed system concepts, requirements and documentation, led vendor selection and oversight, managed acceptance and implementation, and overseen development and production operations.

I contributed to the drafting of Poland's Act on the Integrated Qualifications System (ZSK) and worked on subsequent amendments. This was collaborative legislative work, not sole authorship.

Selected systems and initiatives:

- Integrated Qualifications Register (ZRK);
- Polish Graduate Tracking System (ELA);
- Integrated Qualifications System (ZSK) solutions;
- Implementation and maintenance of the EZD RP electronic document management system;
- Web systems, integrations, cloud services and operational process automation.

---

## Upstream contributions

Beyond my own repositories, I report reproducible defects, regressions, documentation issues and feature proposals directly to the projects I use.

- **Ubuntu / GNOME Mutter**
  - [LP #2170900 — downstream Mutter 51.0 reproduction](https://bugs.launchpad.net/ubuntu/+source/mutter/+bug/2170900/comments/2) — published follow-up to Peter Uithoven's report with local adaptation, test evidence and a reproducible build; not an upstream acceptance.

- **Linux wireless / ath10k**
  - [QCA6174 DMA write-protection fault — research follow-up](https://lore.kernel.org/all/CALmxZEMKtR-A467EU2dzYODt7hkij4Sd2t0Z8En=LsJZFsoedQ@mail.gmail.com/) — published observations from protected management-frame TX tracing and isolated DMA-page experiments in response to existing reports; not a claim of an identical root cause or an accepted kernel fix.

- **Chromium**
  - [#556290470 — Chrome Canary touchpad scrolling regression](https://issues.chromium.org/issues/556290470) — isolated to profile/Variations state and reported with reproduction steps, a workaround, and links to an existing Chromium report and the corresponding code change.

- **OpenAI / Codex**
  - [#38863 — Codex Desktop on Linux defaults spellcheck to en-US and flags Polish text as misspelled](https://github.com/openai/codex/issues/38863)
  - [#35928 — Remote Connections docs contradict the new `codex remote-control pair` CLI workflow](https://github.com/openai/codex/issues/35928)

- **PrintStash**
  - [#70 — Preserve the exact printed artifact/revision and slicer settings for Bambu external print jobs](https://github.com/xiao-villamor/PrintStash/issues/70)
  - [#69 — Bambu LAN on Bambu A1 fails with Paho v2 callbacks, PUBACK handling, cleanup order, and partial MQTT reports](https://github.com/xiao-villamor/PrintStash/issues/69)

<details>
<summary>Historical upstream reports</summary>

- **CopyQ**
  - [#1240 — No history after upgrade to Ubuntu 19.10](https://github.com/hluk/CopyQ/issues/1240)

- **WiFi Signal Strength GNOME extension**
  - [#2 — Error](https://github.com/Tomin1/wifisignalstrength/issues/2)

</details>

---

## Other projects

<details>
<summary>Additional software, automation and infrastructure work</summary>

### Repo Security Scanner

A private central repository security audit system. The current `main` includes a working read-only Gitleaks pilot and checks for secure remote deployments. Additional scanners and a universal release security gate are under separate development and are not presented as completed features.

### Put.io Skip Intro TV

Android TV / Google TV application for Sony Bravia with put.io pairing, Android Keystore token storage, subtitle playback and user-defined intro markers.

### Leki 2.0

Private household inventory application combining Google Sheets / Apps Script, a mobile interface and a local Ubuntu barcode scanner with an append-only movement ledger, stock calculations and inventory reconciliation.

### Bambu / Spoolman / PrintStash

Private 3D-printing infrastructure covering physical filament inventory, Bambu Lab A1 / AMS Lite, Spoolman, automatic consumption tracking, PrintStash and controlled diagnostics of printer communication.

### Ubuntu Desktop Tools

Python/GTK utilities for VPN, firewall and service state, system monitoring, web integrations, local automation and mobile notifications.

### Home infrastructure

Mini-PC based environment with Linux, containers, local reverse proxying, monitoring, Home Assistant and controlled GitHub-first infrastructure automation.

</details>

---

## Technology

`Python` · `C` · `Bash` · `Linux` · `Linux kernel` · `DRM/KMS` · `DMA/IOMMU` · `Ubuntu` · `GTK 3/4` · `Git` · `GitHub Actions` · `GitLab CI/CD` · `Docker` · `systemd` · `Redmine` · `FastAPI` · `Google Apps Script` · `Kotlin` · `Android TV` · `Jetpack Compose` · `ESP-IDF` · `ESP32-S3` · `OpenSCAD`

**Engineering practices:** CI/CD · release management · code review · threat modelling · SHA-256 artifact provenance · fail-closed design · least privilege · automated testing · hardware validation · independent post-deployment readback

## Contact

Warsaw, Poland  
[E-mail](mailto:lbudzynowski@gmail.com)

## Support open-source work

[GitHub Sponsors](https://github.com/sponsors/lbudzynowski) · [PayPal](https://paypal.me/lbudzynowski)