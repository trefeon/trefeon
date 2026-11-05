# Hi there, I'm Abi 👋 (`@trefeon`)

<p align="left">
  <a href="https://github.com/trefeon"><img src="https://img.shields.io/github/followers/trefeon?label=Followers&style=flat-square&color=blue" alt="GitHub Followers"></a>
  <a href="https://github.com/trefeon?tab=repositories"><img src="https://img.shields.io/github/stars/trefeon?label=Total%20Stars&style=flat-square&color=gold" alt="Total Stars"></a>
  <a href="https://linkedin.com/in/trefeon"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Focus-Backend%20%7C%20DevOps%20%7C%20AI%20Infrastructure-2ea44f?style=flat-square" alt="Focus">
</p>

> **Backend & DevOps engineer who likes the unglamorous half of the job: proxies, Docker Compose, CI, and the 3am health check.**
>
> The AI repos are mostly proxies with opinions, turning free model tiers into something a coding agent can actually use. When rate limits get rude, I spread the traffic across a pool of WARP egress nodes instead of writing an angry issue. The 389-rule linter I built to yell at AI slop runs on my own docs, which keeps us both honest. There's also an ops dashboard for stores that don't exist, a Linux port for a 2016 Samsung phone, and native Android TV streaming clients that pull straight from web resolvers.

---

## 🚀 Featured GitHub Projects

### 🤖 AI Engineering, Proxies & Developer Tooling

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/pi-freeflow">🌊 pi-freeflow</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/pi-freeflow?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      </p>
      <p>34 free curated AI models (up to 1M context) for Oh My Pi & Pi. Thin provider plus dumb relay pool to bypass rate limits.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/agentrouter-spoof-proxy">🛡️ agentrouter-spoof-proxy</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/agentrouter-spoof-proxy?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/github/forks/trefeon/agentrouter-spoof-proxy?style=flat-square&color=blue" alt="Forks">
        <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
      </p>
      <p>Fast reverse proxy that exposes AgentRouter's Claude and OpenAI models as a local OpenAI API endpoint. Implements WAF bypass, dynamic header spoofing, automatic model health routing, and one-line cross-platform installers.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/warp-relay-pool">🌀 warp-relay-pool</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/warp-relay-pool?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/badge/MicroWARP-FF6600?style=flat-square" alt="MicroWARP">
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      </p>
      <p>Self-hosted Docker/MicroWARP egress relay pool for AI coding agents — N isolated WARP egress IPs exposed via Cloudflare Quick Tunnels or Tailscale, with a keep-cold prober rotating throttled clients automatically (~1.8 MiB RAM/node).</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/Zed2Api">⚡ Zed2Api</a></h3>
      <p>
        <img src="https://img.shields.io/npm/v/pi-zed-provider?style=flat-square&color=CB3837&logo=npm&logoColor=white" alt="npm">
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      </p>
      <p>pi-zed-provider extension — use a Zed subscription as a native model provider in PI and OMP. Native extension handling account storage, streaming, tool calls, and model catalogs without external gateway processes.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/zero-slop">🧹 zero-slop</a></h3>
      <p>
        <img src="https://img.shields.io/badge/rules-389%20across%207%20domains-2ea44f?style=flat-square" alt="389 rules">
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      </p>
      <p>Zero-config CLI and linting engine scanning prose, UI design, and code for the generic patterns of AI-generated work across <b>389 rules</b> in 7 domains, with CI that gates the project's own docs.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/antigravity-universal-patch">🔧 antigravity-universal-patch</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" alt="Shell">
        <img src="https://img.shields.io/badge/QEMU-FF6600?style=flat-square&logo=qemu&logoColor=white" alt="QEMU">
      </p>
      <p>Universal compatibility patch resolving Antigravity IDE language server SIGILL crashes on older CPUs lacking modern instruction sets via transparent QEMU user-mode emulation. <i>(Archived.)</i></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/trefeon/freebucks-proxy">⚡ freebucks-proxy</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/freebucks-proxy?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/github/forks/trefeon/freebucks-proxy?style=flat-square&color=blue" alt="Forks">
        <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
        <img src="https://img.shields.io/badge/status-deprecated%20%C2%B7%20archived-critical?style=flat-square" alt="Deprecated">
      </p>
      <p>Multi-account OpenAI-compatible gateway for coding models — pooled keys, session lifecycle, and embedded Svelte admin dashboard. <b>Deprecated:</b> archived and no longer maintained; development continues in a private repository.</p>
    </td>
  </tr>
</table>

---

### 📱 Mobile & TV Streaming Applications

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/idlix-tv">📺 idlix-tv</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Android%20TV-Leanback-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android TV">
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
        <img src="https://img.shields.io/badge/Media3%20ExoPlayer-000000?style=flat-square" alt="ExoPlayer">
      </p>
      <p>100% native Android TV streaming client for IDLIX — Leanback UI, hardware decoding via Media3 ExoPlayer, HLS ABR damping, SubDL subtitles, and in-app auto-updates. No backend required.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/idlix-mobile">📱 idlix-mobile</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Android-Mobile%20%26%20Tablet-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android">
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
        <img src="https://img.shields.io/badge/PiP%20%26%20Gestures-4285F4?style=flat-square" alt="Features">
      </p>
      <p>100% native Android phone and tablet streaming client for IDLIX — Netflix-style mobile UI, adaptive tablet layouts, gesture player with Picture-in-Picture, and in-app auto-updates.</p>
    </td>
  </tr>
</table>

---

### ⚡ Embedded Systems, Linux Bringup & IoT

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/STB_B860H">📟 STB_B860H</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Armbian-Linux%206.12%20LTS-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Armbian">
        <img src="https://img.shields.io/badge/Amlogic-S905X-FF6600?style=flat-square" alt="S905X">
        <img src="https://img.shields.io/badge/U--Boot-Recovery-00599C?style=flat-square" alt="U-Boot">
      </p>
      <p>Armbian Linux toolkit and installation guide for ZTE ZXV10 B860H V1/V2 (Amlogic S905X): Debian 12 Bookworm / Linux 6.12 LTS on internal eMMC, plus dead eMMC U-Boot bypass recovery.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/j105f">📱 j105f</a></h3>
      <p>
        <img src="https://img.shields.io/badge/postmarketOS-Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="postmarketOS">
        <img src="https://img.shields.io/badge/TWRP-Recovery-336699?style=flat-square" alt="TWRP">
        <img src="https://img.shields.io/badge/Spreadtrum-SC9830I-FF6600?style=flat-square" alt="SC9830I">
      </p>
      <p>Samsung Galaxy J1 Mini (SM-J105F) revival monorepo: custom TWRP recovery, LineageOS porting tree, and postmarketOS/Alpine booting on vendor Linux 3.10 kernel.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/trefeon/Velesync">📡 Velesync</a></h3>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-MQTT-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
        <img src="https://img.shields.io/badge/Docker-Nginx-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      </p>
      <p>End-to-end IoT telemetry and device monitoring platform powered by MQTT message brokering, asynchronous FastAPI processing, Nginx reverse proxying, and containerized Docker services.</p>
    </td>
  </tr>
</table>

---

### 🖥️ Enterprise IT Operations & Applied Web Apps

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/enterprise-ops-monitor">🏢 enterprise-ops-monitor</a></h3>
      <p>
        <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
        <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      </p>
      <p>Real-time visibility dashboard for End-of-Day operations, store sync health, backups, and role-based access control across a simulated retail branch network.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/groundease">🌱 groundease</a></h3>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
        <img src="https://img.shields.io/badge/Self--Hosted-Wellness-2ea44f?style=flat-square" alt="Wellness">
      </p>
      <p>Evidence-based grounding web application for managing anxiety and acute stress: SOS sessions, SUD pre/post tracking, and 6 guided sensory, breathing, and movement techniques.</p>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack & Skills

<div align="left">

### 💻 Programming Languages
<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" alt="Shell">
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
</p>

### ⚡ Mobile, Embedded & Low-Level Systems
<p>
  <img src="https://img.shields.io/badge/Android%20SDK%20%2F%20Media3-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Linux%20Kernel%20Porting-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux Kernel">
  <img src="https://img.shields.io/badge/Armbian%20Linux-FCC624?style=flat-square&logo=armbian&logoColor=white" alt="Armbian">
  <img src="https://img.shields.io/badge/ESP32%20%2F%20ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32/ESP8266">
  <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT">
  <img src="https://img.shields.io/badge/QEMU%20Emulation-FF6600?style=flat-square&logo=qemu&logoColor=white" alt="QEMU">
</p>

### 🌐 Backend, Web & Databases
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white" alt="Svelte">
  <img src="https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white" alt="Bun">
  <img src="https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white" alt="Hono">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
</p>

### 🚢 Infrastructure, DevOps & Networking
<p>
  <img src="https://img.shields.io/badge/Docker%20%26%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Nginx%20Reverse%20Proxy-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx">
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare">
  <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white" alt="Tailscale">
  <img src="https://img.shields.io/badge/WireGuard%20%2F%20WARP-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard">
  <img src="https://img.shields.io/badge/GitHub%20Actions%20CI-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Linux%20Administration-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Proxmox%20VE-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox">
  <img src="https://img.shields.io/badge/MikroTik%20RouterOS-29323C?style=flat-square&logo=mikrotik&logoColor=white" alt="MikroTik">
</p>

</div>

---

## 📊 GitHub Analytics & Metrics

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=trefeon&theme=tokyonight" alt="Trefeon's GitHub Profile Details" width="100%">
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=trefeon&theme=tokyonight" alt="Top Languages by Repo" width="49%">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=trefeon&theme=tokyonight" alt="GitHub Repository & Contribution Stats" width="49%">
</p>

---

## 🌱 Current Engineering Focus

- 🌐 **AI Gateways & Native Model Providers**: Designing low-latency reverse proxies, TLS fingerprint emulation, and native coding-agent provider extensions in Go and TypeScript (`pi-freeflow`, `agentrouter-spoof-proxy`, `Zed2Api`).
- 🛰️ **Self-Hosted Egress Relay Pools**: Building WARP/WireGuard egress pools with public tunnel exposure and automatic rate-limit rotation for parallel coding agents (`warp-relay-pool`).
- 📺 **Native Android & TV Streaming**: Crafting lightweight, zero-backend streaming clients with hardware-accelerated playback and Leanback UI (`idlix-tv`, `idlix-mobile`).
- 🐧 **Linux Kernel Porting & Embedded Bringup**: Armbian automation on Amlogic TV boxes and postmarketOS / custom recovery bringup on legacy mobile hardware (`STB_B860H`, `j105f`).

---

## 📫 Connect & Collaborate

- **GitHub**: [@trefeon](https://github.com/trefeon)
- **LinkedIn**: [linkedin.com/in/trefeon](https://linkedin.com/in/trefeon)

---

<p align="center">
  <i>"Build useful systems. Automate the boring ones."</i>
</p>
