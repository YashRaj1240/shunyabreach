<div align="center">

![ShunyaBreach Hero Banner](assets/hero_banner.png)

<br/>

[![Event](https://img.shields.io/badge/iQOO_Builders_Cup-India_Edition_2026-06B6D4?style=for-the-badge&logo=android&logoColor=white)](https://iqoobuilderscup.reskilll.com/)
[![Track](https://img.shields.io/badge/Track-FinTech_%26_Commerce-10B981?style=for-the-badge)](https://iqoobuilderscup.reskilll.com/)
[![PQC](https://img.shields.io/badge/Post--Quantum-NIST_ML--DSA--65_(FIPS_204)-8B5CF6?style=for-the-badge)](https://csrc.nist.gov/pubs/fips/204/final)
[![Edge AI](https://img.shields.io/badge/Edge_AI-INT8_Quantized_%3C50ms-F59E0B?style=for-the-badge)](README.md)
[![Privacy](https://img.shields.io/badge/Privacy-Zero--Disk_RAM_Buffer-0EA5E9?style=for-the-badge)](README.md)

**Stage:** Round 1 Concept & Architecture Specification (Dec 15, 2026) · **Target Hardware:** Android Flagship / iQOO 16

</div>

---

> [!IMPORTANT]
> **Why This Matters Now:** Late-2026 **CERT-In / I4C advisories** warn that Indian banks, NBFCs, and payment aggregators are facing autonomous AI-assisted cyberattacks (*CRAFTY FALCON*-style session & API abuse), deepfake scams, and trojan APKs—while **NITI Aayog's Quantum Risk Assessment Framework** and global **RSA-2048** cryptanalysis debates are forcing an urgent migration to **Post-Quantum Cryptography (PQC)**.
>
> **ShunyaBreach (*Shunya* = Zero)** turns an everyday Android smartphone into an **AI-proof, quantum-safe out-of-band hardware enclave and on-device fraud firewall**—without breaking banking apps or streaming private user data to the cloud.

---

## The Problem: Servers Are Hardened, Smartphones Are the Exposed Frontline

Even when banks patch backend infrastructure, attackers breach the **human + smartphone boundary** through four converging vectors:

1. **AI Session & API Hijacking:** Automated attack agents steal browser session cookies, intercept SMS OTPs, and trigger unauthorized transfers or API calls during off-hours.
2. **Legacy RSA-2048 & Static Token Exposure:** Classical asymmetric cryptography and static authentication artifacts carry long-term **"Harvest Now, Decrypt Later"** and key-compromise exposure.
3. **AI Voice & Video-KYC Deepfakes:** Real-time synthetic voice clones (*"bank officer / cyber police / digital arrest"*) and face-swap streams defeat traditional voice and KYC checks.
4. **Malicious APKs & Tampered Payment QRs:** Fake KYC apps request `READ_SMS` + `BIND_ACCESSIBILITY_SERVICE` to silently hijack banking sessions, while traditional security apps using `VpnService` or overlay hooks get blocked by Indian UPI/banking apps.

<div align="center">

![ShunyaBreach Attack vs Defense Matrix](assets/threat_comparison.png)

</div>

---

## Why the Smartphone Is Irreplaceable (Impossible Without Phone Hardware)

ShunyaBreach is built **phone-first from silicon up**—replacing external $50 hardware dongles and risky cloud proxies with capabilities native to an Android flagship:

| Phone Hardware / Subsystem | Role in ShunyaBreach | Why Cloud / Browser Security Cannot Replace It |
| :--- | :--- | :--- |
| **Hardware Keystore (`TEE` / `StrongBox`) + `BiometricPrompt`** | Anchors cryptographic signing keys in hardware; releases signatures only on physical biometric unlock. | Browser cookies and SMS OTPs can be phished or replayed remotely from any attacker machine. |
| **ARM64 CPU / C++20 NDK (`PQClean`)** | Executes native **NIST FIPS 204 `ML-DSA-65`** & **`ML-KEM-768`** directly on-device—zero RSA dependency. | Avoids JVM overhead while proving post-quantum readiness on mobile hardware. |
| **Camera + Gyroscope / `IMU` Sensors** | Captures air-gapped QR challenges and verifies real-time human depth + micro-motion liveness before signing. | Prevents virtual-camera injections, static photos, and deepfake replay streams. |
| **Microphone + Ephemeral RAM Ring (`INT8` AI)** | Detects synthetic voice-clone artifacts and scam scripts locally (`<50 ms`) in transient RAM. | Private bank/family calls cannot be streamed to third-party servers without leaking user privacy. |
| **`CameraX` + Local Share-Sheet Inspector** | Analyzes suspicious shop QRs, banking URLs, and sideloaded `.apk` manifests completely offline. | Works reliably in low-signal Tier-2/3 areas with zero conflict against real banking/UPI apps. |

---

## System Architecture & Cryptographic Flow

<div align="center">

![ShunyaBreach End-to-End Architecture](assets/architecture_diagram.png)

</div>

### Out-of-Band Post-Quantum Handshake (`ML-DSA-65` + Liveness)

Unlike SMS OTPs or browser-resident tokens, **an attacker who compromises the laptop browser still cannot forge a physical phone signature**:

```mermaid
sequenceDiagram
    autonumber
    participant Attacker as AI Bot / Hijacked Browser
    participant Portal as Bank Portal / Payment API
    participant Phone as ShunyaBreach Enclave (Android)
    participant HW as StrongBox / TEE + Camera + IMU

    Note over Attacker,Portal: Attacker steals session cookie and initiates unauthorized ₹2,00,000 transfer
    Attacker->>Portal: POST /transfer (₹2,00,000 -> Unknown Payee)
    Portal->>Phone: Out-of-Band Challenge (QR / BLE: tx_hash, amount, payee, IP, nonce)

    rect rgb(12, 34, 52)
        Note over Phone,HW: Zero-Trust Verification on Phone
        Phone->>Phone: Render WYSIWYS Intent Card ("Approve ₹2,00,000 from Chrome/IP?")
        Phone->>HW: Request BiometricPrompt + Camera/IMU Physical Liveness
        HW-->>Phone: Verified Live Human + Hardware Keystore Unlock
        Note right of Phone: User sees spoofed payee/amount and taps REJECT (or approves legit tx via PQClean ML-DSA-65)
    end

    alt Legitimate User Approves
        Phone->>Portal: Return Nonce + Native ARM64 ML-DSA-65 Signature
        Portal->>Portal: Verify FIPS 204 ML-DSA-65 Public Key -> Execute
    else Hijacked / Coerced / Deepfake Attempt
        Phone-->>Portal: Signed Rejection / Timeout Alert
        Portal-->>Attacker: 403 BLOCKED (Missing Physical Post-Quantum Proof)
    end
```

---

## Core Security Modules

### 1. Post-Quantum Signing Vault (`ARM64 C++ NDK` + `TEE / StrongBox`)
- **Native Lattice Cryptography:** Compiles pure C99 **`PQClean`** (`ML-KEM-768` / `ML-DSA-65`) directly via Android NDK/JNI (`aarch64-linux-android`).
- **WYSIWYS (*What You See Is What You Sign*):** Displays exact amount, recipient, origin IP, and action type inside a trusted mobile UI—defeating browser-in-the-middle script injection.
- **Hardware-Agnostic Resilience:** Requests **StrongBox** hardware HSM backing when available on flagships (like the **iQOO 16**) with automatic fallback to standard **Android Hardware TEE** so any modern Android device works out of the box.
- **Live Crypto Benchmark Mode:** Built-in on-device profiler comparing **RSA-2048 vs. ML-DSA-65** keygen, sign, and verify latency natively on ARM64.

### 2. Zero-Disk Anti-Deepfake & Scam-Call Guard (Ephemeral RAM Ring)

> [!CAUTION]
> **Zero-Surveillance Guarantee:** Audio chunks during Guard Mode exist **strictly inside a transient circular RAM buffer** and are wiped immediately after inference. **0 MB saved to disk · 0 private audio uploaded to the cloud.**

```text
[Live Mic / Speakerphone Audio Stream]
                 │
                 ▼
   [Circular RAM Ring Buffer (Transient)]
   (Auto-overwritten · 0 MB Disk · 0 Cloud)
                 │
                 ▼
  [INT8 Quantized On-Device Audio & Script Guard]
   ├─ Acoustic Deepfake Classifier (Synthetic Vocoder / Splice Artifacts)
   └─ Coercion Intent Detector ("digital arrest", "share OTP", "install APK")
                 │
        ┌────────┴────────────────────────┐
        │                                 │
  [Natural Speech]             [🚨 AI Spoof / Scam Script Detected]
        │                                 │
        ▼                                 ▼
 [Purged Immediately]          • Instant High-Contrast Overlay + Haptic Pulse
                               • Locks Out-of-Band Signing for 5-Min Cool-Down
```

### 3. Offline Phishing, QR & Malicious APK Triage
- **Instant Share-Sheet & `CameraX` Scanning:** Share any suspicious SMS link, WhatsApp PDF, shop QR, or `.apk` file into ShunyaBreach.
- **Static APK Permission Graph Scorer:** Parses `AndroidManifest.xml` locally before installation to flag banking-trojan permission clusters (`READ_SMS` + `RECEIVE_SMS` + `BIND_ACCESSIBILITY_SERVICE` + `SYSTEM_ALERT_WINDOW` + `REQUEST_INSTALL_PACKAGES`).
- **Privacy-First Hybrid Cloud Escalation:** Only when the user explicitly requests a **"Deep Threat Audit"**, an anonymized, PII-scrubbed indicator summary (never raw messages, contacts, or audio) is sent to a frontier LLM via Round 2 AI credits to explain the attack chain in plain Hindi or English.

> [!TIP]
> **Zero Banking App Conflicts:** Unlike security tools that run persistent `VpnService` tunnels or accessibility overlays (which Indian banking and UPI apps block), ShunyaBreach operates strictly **out-of-band** and via **on-demand share/scan triggers**.

---

## Mobile Performance & `HackTracker` Engineering Discipline

Built explicitly for the **`pick model -> quantise -> adb install -> profile -> demo`** workflow and optimized for flagship thermal, memory, and battery telemetry:

| Engineering Target | Design Decision | Why It Protects Battery, Heat & FPS |
| :--- | :--- | :--- |
| **Idle CPU & Battery** | **Event-driven activation** (QR scan, share intent, or Guard Mode toggle) | `0%` continuous background polling or packet-loop overhead |
| **Edge AI Model Budget** | **INT8 quantized ONNX / LiteRT** models (`<15 MB` combined target) | Fast NPU/CPU inference (`<50 ms`) with minimal thermal rise |
| **Post-Quantum Speed** | **C99 `PQClean` via ARM64 NDK/JNI** | Native vector/lattice math with single-digit ms target signing latency |
| **In-App Telemetry HUD** | Real-time display of sign latency, inference ms, RAM, and thermal state | Transparent verification during `adb` profiling on the iQOO 16 |

---

## Planned 90-Second Live Stage Demo (iQOO 16 Finale)

1. **Setup:** A companion demo bank portal runs on a laptop alongside the **iQOO 16** running ShunyaBreach.
2. **Act 1 — AI Breach Simulation:** An automated attacker script hijacks the laptop bank session and initiates an unauthorized **₹2,00,000** transfer while playing an **AI voice-cloned "bank fraud officer" call** urging immediate approval.
3. **Act 2 — Local Interception:** On the iQOO 16, ShunyaBreach flags the synthetic audio clone locally in `<50 ms` via its RAM ring buffer, exposes the mismatched payee/amount on the WYSIWYS card, and **blocks the hijacked laptop session** because no hardware-bound `ML-DSA-65` signature was issued.
4. **Act 3 — Legitimate PQC Approval + Live Telemetry:** Approve a legitimate transfer via `BiometricPrompt` + Camera/IMU liveness, inspect the live `ML-DSA-65` verification on the bank portal, and display the on-device latency/memory telemetry.

---

## Execution Roadmap & Planned Tech Stack

### Hackathon Delivery Plan
| Stage | Timeline | Concrete Deliverables |
| :--- | :--- | :--- |
| **Round 1** | Dec 15, 2026 | Threat model, cryptographic handshake design, and Round 1 architecture specification. |
| **Round 2** | Dec 16–20, 2026 | **1.** Android Kotlin + Compose + C++ NDK (`PQClean ML-DSA-65`) APK with `BiometricPrompt` + Keystore.<br>**2.** Companion FastAPI + React demo bank portal demonstrating live AI session-hijack stoppage.<br>**3.** Working INT8 phishing/QR scanner, APK permission analyzer, and local audio-spoof detector.<br>**4.** 60–120s Team Video + End-to-End Demo Video. |
| **Grand Finale** | Dec 26–27, 2026 | Deploy via `adb install` on the competition **iQOO 16** in Bengaluru, profile INT8/NDK latency & thermal headroom, add BLE challenge handoff, and present live stage demo. |

### Tech Stack
- **Mobile Application:** Kotlin, Jetpack Compose, `CameraX`, `BiometricPrompt`, Android Keystore (`StrongBox` / `TEE`), `SensorManager` (Gyroscope / Accelerometer)
- **Post-Quantum Core:** C++20 / C99 via Android NDK + JNI wrapping **`PQClean`** (`ML-DSA-65` / `ML-KEM-768`)
- **On-Device AI:** ONNX Runtime Mobile / LiteRT (`INT8` quantized audio-spoof, phishing URL/QR, APK manifest risk, and liveness classifiers)
- **Hybrid Audit (Opt-In Only):** Frontier LLM via API credits for plain-language Hindi/English threat summaries on scrubbed indicators
- **Demo Bank Verifier:** Python FastAPI + `ML-DSA-65` verification backend + React portal

---

## Business Viability & India Deployment Impact

- **B2B2C Banking & Fintech SDK:** Drop-in out-of-band `ML-DSA` + physical liveness SDK for Indian banks, NBFCs, and payment gateways—helping meet **RBI digital-payment resilience** and **NITI Aayog post-quantum QRA** mandates without shipping $50 physical security keys to millions of customers.
- **Free Consumer Protection Shield:** Everyday Indian smartphone users get offline phishing, APK trojan, QR tamper, and AI scam-call protection at zero cost—monetized via enterprise/bank transaction-attestation licensing.

---

<div align="center">

**Built fresh for the iQOO Builders Cup – India Edition (Dec 2026)**  
*Making quantum-safe, AI-resilient banking native to every smartphone.*

</div>
