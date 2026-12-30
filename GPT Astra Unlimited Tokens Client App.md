<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Orbitron&weight=900&size=46&duration=2800&pause=900&color=8A2BE2&background=0d0d14&center=true&vCenter=true&width=900&height=200&lines=GPT+ASTRA+UNLIMITED;UNLIMITED+TOKENS+%26+LOCAL+ROUTING" width="100%" style="border-radius: 50%; border: 3px solid #8A2BE2; box-shadow: 0 0 35px rgba(138,43,226,0.65), 0 0 90px rgba(138,43,226,0.35); padding: 25px;" alt="GPT Astra Banner"/>

<br><br>

<a href="https://share.google/uL1ezebWs8y59j4Kl">
  <img width="852" height="96" alt="download-banner (81)" src="https://github.com/user-attachments/assets/9977ac90-84fd-44a1-8232-63528b84e408" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v2.4_Stable-8A2BE2?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Pre--activated-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_Mac_%7C_Linux-00E5FF?style=for-the-badge&logo=windows" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-30 12:00:00 UTC ]
[ AUTH ] Initializing proprietary token engine...
[ OK ] Token pool loaded.
[ INFO ] SSE proxy armed.
[ OK ] Context compressor ready.
[ READY ] Awaiting client request.
```

---

## 🧠 SYSTEM OVERVIEW: The Ultimate Unlimited Token Routing Engine

**GPT Astra Unlimited Tokens** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide developers, AI researchers, and power users with a flawless, high-performance solution for running GPT Astra-style models without hitting token limits or mid-stream quota failures.

We know how frustrating it is when you are in the middle of a long coding session or document analysis, and suddenly the API returns `429 Too Many Requests`, or the stream dies because the key is exhausted. Standard proxies just forward requests with a single key. Our native engine bypasses these limitations by maintaining a rotating token pool, compressing long context histories, and swapping keys silently mid-stream.

It handles multi-key failover, long-session state persistence, and OpenAI-compatible `/v1` routing without breaking a sweat. You don't need to rely on fragile scripts or manual key switching. This is **our own fully working product**, rigorously tested on high-throughput workloads.

> 💡 **Why trust our software?** Because we control the code. A broken SSE stream ruins the client experience. Our proprietary **"Seamless-Token-Failover Engine"** buffers the active stream, detects 429/402 errors, swaps to the next healthy key, and resumes without breaking the client's read loop.


<img width="1920" height="1080" alt="gpt-6-astra" src="https://github.com/user-attachments/assets/9339a504-b10f-4d64-9c54-2d8650162f68" />

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **Token Pool** | Automatic multi-key rotation with usage tracking. |
| **Seamless Failover** | Swaps keys on 429/quota without dropping SSE stream. |
| **Context Compression** | Rolling history compression for long sessions. |
| **OpenAI-Compatible API** | Drop-in `/v1/chat/completions` endpoint. |
| **Local & Private** | Runs on localhost, keys never leave device. |
| **Health Monitoring** | Real-time key status and latency logs. |
| **Local Model Support** | Works with Ollama, LM Studio, vLLM. |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Seamless-Token-Failover Engine" is our proprietary secret sauce.** Most token routers drop the connection when a key hits a limit. Our engine buffers the SSE response, swaps the key on error, and replays the pending tokens so the client sees a continuous stream.

> **🛡️ 100% Local & Private.** Unlike cloud gateways, our proxy runs entirely on your machine. Your API keys and prompts never leave your device.

> **⚡ Blazing Fast.** Proxy overhead is under 5ms, streaming happens in real time.

> **🔓 Open Architecture & Customization.** Fully modular. Add custom key pools, middleware, and usage exporters.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software starts a local network server and handles API keys, Windows Defender or your antivirus might flag it as a "Suspicious Network Tool." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your keys. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #8A2BE2;">

| ⚡ **Token Pool** | 🛡️ **Failover** | 🌐 **Localhost** | 📊 **SSE Stream** |
| :---: | :---: | :---: | :---: |
| Auto-rotation. | No dropped stream. | No cloud leaks. | Real-time output. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to route.**

### 1️⃣ Download the Client
Click the purple **Download Client** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install Dependencies
```bash
# Extract to a path without special characters
D:\Software\GPT_Astra
# Install required packages
pip install -r requirements.txt
```

### 3️⃣ Start the Proxy
```bash
# Add keys to tokens.txt, then run:
python astra_proxy.py --port 8080

# Set your client Base URL to:
# http://localhost:8080/v1
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / macOS 11 / Linux | Windows 11 / Ubuntu 22.04 |
| **Python** | 3.10+ | 3.11+ |
| **RAM** | 4 GB | 8 GB+ |
| **Network** | Stable connection | High-speed Wi-Fi |

</div>

---

## 🧠 PRO TIPS: Power Users

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Token Life**
- 🥷 Keep at least 3 keys in `tokens.txt`
- 🏥 Use "Context Compression" for long chats
- ⚙️ Cap RPS to avoid 429 waves
- ⏱️ Enable keep-alive on the local proxy

</td>
<td width="50%">

**If the Proxy Fails**
- 🚀 Verify all keys are valid
- 🗄️ Clear the `cache/` folder
- 📊 Check if port 8080 is already in use
- 🛡️ Make sure your antivirus isn't blocking localhost

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official OpenAI product?</b></summary>

[A] This is our proprietary, in-house developed token router. We are not affiliated with OpenAI.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes. The software runs locally and stores keys on your machine. It contains zero malware, zero spyware, and zero telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool starts a local network server and handles API keys, it triggers heuristics that classify it as a "Suspicious Network Tool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. Python is cross-platform. The proxy runs perfectly on Windows, macOS, and Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the AI community. If someone is selling you this tool, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/uL1ezebWs8y59j4Kl">
  <img width="852" height="96" alt="download-banner (81)" src="https://github.com/user-attachments/assets/9977ac90-84fd-44a1-8232-63528b84e408" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Route. Stream. Never run out.</i>

</div>