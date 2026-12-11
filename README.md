# Hi, I'm Abi 👋 · `@trefeon`

<p align="left">
  <a href="https://github.com/trefeon"><img src="https://img.shields.io/github/followers/trefeon?label=Followers&style=flat-square&color=blue" alt="GitHub Followers"></a>
  <a href="https://github.com/trefeon?tab=repositories"><img src="https://img.shields.io/github/stars/trefeon?label=Total%20Stars&style=flat-square&color=gold" alt="Total Stars"></a>
  <a href="https://linkedin.com/in/trefeon"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Focus-Backend%20%7C%20DevOps%20%7C%20AI%20Infrastructure-2ea44f?style=flat-square" alt="Focus">
</p>

> **Backend & DevOps engineer who likes the unglamorous half of the job: proxies, Docker Compose, CI, and the 3am health check.**
>
> Most of my public work sits where backend services meet infrastructure: Go and TypeScript API proxies, self-hosted WARP egress relay pools, native coding-agent provider extensions, and a 389-rule linter that gates my own docs in CI. Outside AI tooling, I build real-time ops and IoT telemetry stacks, maintain Linux bringup trees for a 2016 Samsung phone and an Amlogic TV box, and write Vulkan/SPIR-V performance tooling for Adreno GPUs.

---

## 🚀 Selected Original Projects

*All repositories below are original builds (no forks).*

### 🌐 Backend Infrastructure, Networking & Developer Tooling

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/pi-freeflow">🌊 pi-freeflow</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/pi-freeflow?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/github/forks/trefeon/pi-freeflow?style=flat-square&color=blue" alt="Forks">
        <img src="https://img.shields.io/npm/v/pi-freeflow?style=flat-square&color=CB3837&logo=npm&logoColor=white" alt="npm">
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      </p>
      <p>Multi-provider AI routing extension and relay proxy for Oh My Pi and Pi coding agents: 30+ verified free models plus dynamic model discovery (up to 1M context), thin provider architecture, distributed relay pooling, and tool-call diagnostics.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/warp-relay-pool">🌀 warp-relay-pool</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/warp-relay-pool?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/github/forks/trefeon/warp-relay-pool?style=flat-square&color=blue" alt="Forks">
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
        <img src="https://img.shields.io/badge/MicroWARP-FF6600?style=flat-square" alt="MicroWARP">
      </p>
      <p>Self-hosted Docker and MicroWARP egress relay pool exposing N isolated WARP egress IPs over Cloudflare Quick Tunnels or Tailscale Mesh-VPN, fronted by a per-port relay router with automated keep-cold health probing (~1.8 MiB RAM/node).</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/agentrouter-spoof-proxy">🛡️ agentrouter-spoof-proxy</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/agentrouter-spoof-proxy?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/github/forks/trefeon/agentrouter-spoof-proxy?style=flat-square&color=blue" alt="Forks">
        <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      </p>
      <p>Cross-platform single-binary Go reverse proxy exposing an OpenAI-compatible local API with automated model health routing, profile-based upstream compatibility, a 15-25 MB Docker image, and one-command Linux systemd and container installers.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/zero-slop">🧹 zero-slop</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/zero-slop?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/badge/rules-389%20across%207%20domains-2ea44f?style=flat-square" alt="389 rules">
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      </p>
      <p>Zero-config CLI and static rules engine scanning prose, UI code, and engineering docs for generic AI-generated patterns across <b>389 rules</b> in 7 domains, with GitHub Actions CI gating the repository's own documentation.</p>
    </td>
  </tr>
</table>

### 🔌 Native AI Coding-Agent Provider Extensions

| Repository | Stack | Overview |
| :--- | :--- | :--- |
| [**Zed2Api**](https://github.com/trefeon/Zed2Api) <img src="https://img.shields.io/npm/v/pi-zed-provider?style=flat-square&color=CB3837&logo=npm&logoColor=white" alt="npm"> | TypeScript | Native `pi-zed-provider` extension for Pi and Oh My Pi: in-process account storage, token refresh, streaming, tool calls, and live model catalogs with no external gateway daemon. |
| [**pi-zcode-provider**](https://github.com/trefeon/pi-zcode-provider) | TypeScript | Direct ZCode / Z.ai Start Plan provider extension for Pi and Oh My Pi with OS keyring credential decryption, live version and model catalog sync, and no background desktop app required. |
| [**pi-commandcode-go-provider**](https://github.com/trefeon/pi-commandcode-go-provider) | TypeScript | Custom provider extension connecting Command Code Go accounts to Pi and Oh My Pi with a live auto-updating model catalog and native protocol adaptation. |

### 🖥️ Enterprise Operations & Applied Web Apps

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/enterprise-ops-monitor">🏢 enterprise-ops-monitor</a></h3>
      <p>
        <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
        <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      </p>
      <p>Real-time operations visibility dashboard for End-of-Day workflows, store sync health, backups, agent status, role-based access control, and after-hours activity across a simulated retail branch network.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/groundease">🌱 groundease</a></h3>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
        <img src="https://img.shields.io/badge/Self--Hosted-2ea44f?style=flat-square" alt="Self-Hosted">
      </p>
      <p>Self-hosted TypeScript web and API monorepo for evidence-based anxiety grounding: SOS emergency session flow, pre/post SUD distress tracking, and 6 guided sensory, breathing, and cognitive techniques.</p>
    </td>
  </tr>
</table>

### ⚡ Systems, Linux Bringup, GPU Tooling & IoT

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/snapdragon-8s-gen4-sm8735-adreno825-peanuts-kit">🎮 snapdragon-8s-gen4-sm8735-adreno825-peanuts-kit</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Vulkan%20%2F%20SPIR--V-AC162C?style=flat-square&logo=vulkan&logoColor=white" alt="Vulkan">
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
        <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square" alt="PowerShell">
      </p>
      <p>Optimization and build kit for Qualcomm Snapdragon 8s Gen 4 (SM8735) / Adreno 825 (Gen8): modular C patches, an offline SPIR-V shader library optimizer, a reproducible Mesa Turnip Gen8 Android 17 build recipe, and a non-root thermal/power A/B benchmark suite.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/Velesync">📡 Velesync</a></h3>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
        <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT">
        <img src="https://img.shields.io/badge/Docker%20%26%20Nginx-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      </p>
      <p>Containerized IoT telemetry and device monitoring stack built on asynchronous FastAPI, Eclipse Mosquitto MQTT brokering, SQLite persistence, Nginx reverse proxying, and a live web dashboard.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/STB_B860H">📟 STB_B860H</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Armbian-Linux%206.12%20LTS-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Armbian">
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
        <img src="https://img.shields.io/badge/U--Boot-Recovery-00599C?style=flat-square" alt="U-Boot">
      </p>
      <p>Armbian Linux toolkit, automation scripts, and installation guide for ZTE ZXV10 B860H V1/V2 (Amlogic S905X): Debian 12 Bookworm / Linux 6.12 LTS on internal eMMC plus dead-eMMC U-Boot bypass recovery.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/j105f">📱 j105f</a></h3>
      <p>
        <img src="https://img.shields.io/badge/postmarketOS-Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="postmarketOS">
        <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C">
        <img src="https://img.shields.io/badge/TWRP-Recovery-336699?style=flat-square" alt="TWRP">
      </p>
      <p>Samsung Galaxy J1 Mini (SM-J105F) revival monorepo: CI-verified custom TWRP 3.7.0 recovery, LineageOS porting tree, and postmarketOS/Alpine Linux bringup on the vendor 3.10 kernel.</p>
    </td>
  </tr>
</table>

### 📦 Archived Open-Source Projects

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/freebucks-proxy">⚡ freebucks-proxy</a></h3>
      <p>
        <img src="https://img.shields.io/github/stars/trefeon/freebucks-proxy?style=flat-square&color=yellow" alt="Stars">
        <img src="https://img.shields.io/github/forks/trefeon/freebucks-proxy?style=flat-square&color=blue" alt="Forks">
        <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
        <img src="https://img.shields.io/badge/status-archived-lightgrey?style=flat-square" alt="Archived">
      </p>
      <p>Multi-account OpenAI-compatible gateway for coding models featuring pooled keys, session lifecycle management, and an embedded Svelte admin dashboard. Archived and no longer maintained.</p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/trefeon/antigravity-universal-patch">🔧 antigravity-universal-patch</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" alt="Shell">
        <img src="https://img.shields.io/badge/QEMU-FF6600?style=flat-square&logo=qemu&logoColor=white" alt="QEMU">
        <img src="https://img.shields.io/badge/status-archived-lightgrey?style=flat-square" alt="Archived">
      </p>
      <p>Compatibility patch resolving IDE language-server SIGILL crashes on older CPUs lacking modern instruction sets via transparent QEMU user-mode emulation. Archived.</p>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack & Skills

<div align="left">

### 💻 Languages
<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" alt="Shell">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square" alt="PowerShell">
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
</p>

### 🚢 Infrastructure, DevOps & Networking
<p>
  <img src="https://img.shields.io/badge/Docker%20%26%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Nginx%20Reverse%20Proxy-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx">
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare">
  <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white" alt="Tailscale">
  <img src="https://img.shields.io/badge/WireGuard%20%2F%20WARP-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard">
  <img src="https://img.shields.io/badge/GitHub%20Actions%20CI-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Linux%20%26%20systemd-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Proxmox%20VE-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox">
  <img src="https://img.shields.io/badge/MikroTik%20RouterOS-29323C?style=flat-square&logo=mikrotik&logoColor=white" alt="MikroTik">
</p>

### 🌐 Backend, Web & Data
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white" alt="Bun">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white" alt="Svelte">
  <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
</p>

### ⚡ Systems, Embedded & Low-Level
<p>
  <img src="https://img.shields.io/badge/Linux%20Kernel%20Porting-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux Kernel">
  <img src="https://img.shields.io/badge/Armbian%20Linux-FCC624?style=flat-square&logo=armbian&logoColor=white" alt="Armbian">
  <img src="https://img.shields.io/badge/Vulkan%20%2F%20SPIR--V-AC162C?style=flat-square&logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/U--Boot-00599C?style=flat-square" alt="U-Boot">
  <img src="https://img.shields.io/badge/ESP32%20%2F%20ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32/ESP8266">
  <img src="https://img.shields.io/badge/QEMU%20Emulation-FF6600?style=flat-square&logo=qemu&logoColor=white" alt="QEMU">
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

- 🌐 **Backend Proxies & AI Infrastructure**: Building low-latency Go and TypeScript proxies, multi-provider routing layers, health checks, and native coding-agent provider extensions (`pi-freeflow`, `agentrouter-spoof-proxy`, `Zed2Api`, `pi-zcode-provider`, `pi-commandcode-go-provider`).
- 🛰️ **Self-Hosted Networking & DevOps**: Operating containerized Docker/MicroWARP egress relay pools with Cloudflare Tunnel and Tailscale routing, systemd automation, and CI quality gates (`warp-relay-pool`, `zero-slop`).
- 🖥️ **Operations & Telemetry Systems**: Designing real-time operational monitoring dashboards and containerized FastAPI/MQTT pipelines (`enterprise-ops-monitor`, `Velesync`).
- 🐧 **Linux Systems & GPU Tooling**: Maintaining Armbian and postmarketOS hardware bringup trees alongside offline SPIR-V and Mesa Turnip optimization workflows (`STB_B860H`, `j105f`, `snapdragon-8s-gen4-sm8735-adreno825-peanuts-kit`).

---

## 📫 Open to Opportunities & Collaboration

Open to **Backend**, **DevOps**, and **Infrastructure Engineering** roles.

- **GitHub**: [@trefeon](https://github.com/trefeon)
- **LinkedIn**: [linkedin.com/in/trefeon](https://linkedin.com/in/trefeon)

---

<p align="center">
  <i>"Build useful systems. Automate the boring ones."</i>
</p>
