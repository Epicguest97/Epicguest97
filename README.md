<div align="center">
  <a href="https://mehul.sbs">
    <img src="./assets/header.svg" alt="Mehul Kaushik: while (true) { learn(); build(); ship(); }" width="100%" />
  </a>
</div>

<p align="center">
  <a href="https://mehul.sbs"><img src="https://img.shields.io/badge/Portfolio-mehul.sbs-34d399?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://blog.mehul.sbs"><img src="https://img.shields.io/badge/Blog-blog.mehul.sbs-38bdf8?style=for-the-badge&logo=hashnode&logoColor=white" alt="Blog" /></a>
  <a href="https://github.com/Epicguest97?tab=repositories"><img src="https://img.shields.io/badge/Repos-all_of_them-c084fc?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" /></a>
</p>

### Hey, I'm Mehul 👋

I build things end to end: a backend in Go, an iOS app, an LLM agent, a smart contract, whatever the problem needs. Most of my projects start at a hackathon and get finished after it.

```ts
const mehul = {
  builds:   ["full-stack web apps", "LLM agents & RAG", "Go systems tools", "iOS apps"],
  likes:    ["hackathons", "security", "making data honest about its uncertainty"],
  now:      "contributing to open source (post-quantum crypto tooling)",
  motto:    "endless pursuit > knowledge of all",
};
```

---

### 🏗️ Things I've built

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/clear-air-window">🌫️ Clear Air Window</a></h4>
      When and where to step out during Delhi NCR's winter smog: the cleanest hour for your activity, places near you with their air quality, and a fair meet-up spot for a group.<br/>
      <sub>WeMakeDevs × AWS Winter Hacks 2026 · JavaScript</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/pinelabs-hackathon-dump-">💳 Merchant Co-pilot</a></h4>
      Merchants ask payment questions in plain language ("why is yesterday's payout short?") and an LLM agent answers by calling payment tools. Fraud rules, RBAC and webhooks included.<br/>
      <sub>Pine Labs hackathon · TypeScript · LangChain · AWS Bedrock · <a href="https://epicguest97.github.io/pinelabs-hackathon-dump-/">live demo</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/MITMPL_Mehul_hackathon">📈 Financial News Intelligence Engine</a></h4>
      Ingests news from RSS, Reddit and global events, scores sentiment with FinBERT, classifies events with DeBERTa-v3, and turns it all into portfolio risk impact scores.<br/>
      <sub>S&amp;P Global × Crisil hackathon · Python · FastAPI</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/SnapBite">🍱 SnapBite</a></h4>
      iOS app: snap a photo of your meal, detect the foods, estimate calories and macros, and log them to a food diary with daily goals.<br/>
      <sub>Swift · iOS · object detection</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/Distributed-Secure-API-Gateway">🛡️ Distributed Secure API Gateway</a></h4>
      A cloud-native API gateway: JWT / API key / OAuth2 auth, RBAC, Redis sliding-window rate limiting, response caching and dynamic routing.<br/>
      <sub>Go · Redis</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/Container-Runtime-Security-Platform">🐳 Container Runtime Security Platform</a></h4>
      Watches Docker containers in real time, detects suspicious behaviour, and streams security alerts to a live dashboard.<br/>
      <sub>Go · Docker · Linux</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/AskPDF">📄 AskPDF</a></h4>
      A RAG system for PDFs: async ingestion through a Redis queue, text extraction, chunking, embeddings and question answering with Gemini.<br/>
      <sub>Node.js · Express · MongoDB · Redis</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/killswitch">⏳ DeadSwitch</a></h4>
      A digital-inheritance DApp: ETH goes to a nominated beneficiary when the owner stops checking in.<br/>
      <sub>Solidity · Ethereum · <a href="https://kill.mehul.sbs">live</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/crop-recom">🌾 Crop Advisor</a></h4>
      Describe your farm in plain English ("5 acres of red soil in Karnataka with a borewell") and get crop recommendations from agronomic formulas. No ML, no black box.<br/>
      <sub>Python standard library · <a href="https://crop-recom-rho.vercel.app">live</a></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Epicguest97/sewa">🏛️ Sewa Setu</a></h4>
      An old-age pension application portal: mobile verification, multilingual forms, document upload and departmental review, hardened for correctness and security.<br/>
      <sub>Flask · PostgreSQL · <a href="https://sewa.mehul.sbs">live</a></sub>
    </td>
  </tr>
</table>

---

### 🌱 Open source

Contributing to [**pqc-migration-skill**](https://github.com/sujalmallick/pqc-migration-skill), an AI-agent skill that audits codebases for quantum-vulnerable cryptography:

| PR | What it does | Status |
| :--- | :--- | :--- |
| [#314](https://github.com/sujalmallick/pqc-migration-skill/pull/314) | Make `--json` and `--json-out` emit the identical payload | ![](https://img.shields.io/github/pulls/detail/state/sujalmallick/pqc-migration-skill/314?style=flat-square&label=) |
| [#315](https://github.com/sujalmallick/pqc-migration-skill/pull/315) | Flag nginx `ssl_dhparam` (classical DHE key exchange) | ![](https://img.shields.io/github/pulls/detail/state/sujalmallick/pqc-migration-skill/315?style=flat-square&label=) |
| [#316](https://github.com/sujalmallick/pqc-migration-skill/pull/316) | Flag .NET `ECDiffieHellmanCng` / `ECDiffieHellmanOpenSsl` | ![](https://img.shields.io/github/pulls/detail/state/sujalmallick/pqc-migration-skill/316?style=flat-square&label=) |

---

### 🧰 Tools I reach for

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,go,swift,cpp,react,nodejs,express,flask,fastapi,postgres,mongodb,redis,prisma,solidity,aws,docker,vercel,linux&perline=10" alt="Python, TypeScript, JavaScript, Go, Swift, C++, React, Node.js, Express, Flask, FastAPI, PostgreSQL, MongoDB, Redis, Prisma, Solidity, AWS, Docker, Vercel, Linux" />
</p>

---

### 📊 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Epicguest97&theme=tokyonight&hide_border=true&background=0b1020&ring=34d399&fire=38bdf8&currStreakLabel=34d399" alt="GitHub streak stats" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Epicguest97/Epicguest97/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Epicguest97/Epicguest97/output/snake.svg" />
  <img alt="Contribution snake eating my commit graph" src="https://raw.githubusercontent.com/Epicguest97/Epicguest97/output/snake-dark.svg" width="100%" />
</picture>

<p align="center">
  <sub><i>"If given a choice between knowledge of all or endless pursuit of it, I will choose endless pursuit." — Sheldon</i></sub>
</p>
