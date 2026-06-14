<div align="center">

```
██╗ █████╗ ██████╗  ██████╗
██║██╔══██╗██╔══██╗██╔═══██╗
██║███████║██████╔╝██║   ██║
██║██╔══██║██╔══██╗██║   ██║
██║██║  ██║██║  ██║╚██████╔╝
╚═╝╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝
```

**We build software for startups — and ship our own.**

[![Website](https://img.shields.io/badge/iaro.net-live-00f5ff?style=flat-square&logo=globe&logoColor=black)](https://iaro.net)
[![GitHub Org](https://img.shields.io/badge/github-iaro--labs-7b2fff?style=flat-square&logo=github)](https://github.com/iaro-labs)
[![Contact](https://img.shields.io/badge/email-info@iaro.net-ff3cac?style=flat-square&logo=mail.ru&logoColor=white)](mailto:info@iaro.net)
[![License](https://img.shields.io/badge/license-MIT-00f5ff?style=flat-square)](LICENSE)

</div>

---

## `$ whoami`

**iaro** is a software lab operated by **Dedu LTD**. We design and ship software for early-stage startups — mobile apps, web platforms, AI integrations, and automation systems. We also build and publish our own open-source tools.

We believe small teams can build extraordinary software. Every project we touch is treated as if it were our own product.

---

## `$ cat services.txt`

| Service | Stack | Status |
|---|---|---|
| 📱 Mobile Development | Unity · React Native · Swift · Kotlin | ✅ Active |
| 🌐 Web Applications | Node.js · Next.js · PostgreSQL | ✅ Active |
| 🤖 AI Integration | Claude · GPT-4o · LangChain · n8n | ✅ Active |
| ⚙️ Workflow Automation | n8n · Webhooks · CI/CD | ✅ Active |
| 🔗 API Development | REST · GraphQL · Docker | ✅ Active |
| 🛠️ Open Source Tools | Various | ✅ Active |

---

## `$ ls projects/`

### 🔵 [code-review](https://github.com/iaro-labs/code-review)
> Automatic GitHub PR code review powered by GPT-4o

An n8n workflow that hooks into any GitHub repository via webhook and automatically reviews every pull request using GPT-4o. Leaves inline comments, flags potential bugs, and scores code quality — all without human intervention.

```bash
# How it works
git push origin feature/my-branch
→ PR opened
→ Webhook fires to n8n.iaro.net
→ GPT-4o reviews diff
→ Review posted as GitHub comment
→ Team notified via Slack
```

**Stack:** n8n · GPT-4o · GitHub Webhooks · Docker  
**Deploy:** Self-hosted on VPS (`n8n.iaro.net`)  
**Status:** `production` · actively maintained

---

### 🟣 [fruity-chop](https://github.com/iaro-labs/-fruity-chop)
> A fruit-slicing mobile game for kids — built in Unity 6.3

A casual Android game built with Unity 6.3 LTS. Players slice falling fruits using touch gestures while avoiding bombs. Designed for children aged 4–10 with bright visuals and satisfying physics.

**Features:**
- Real-time physics-based slicing
- Combo system with score multipliers
- Heart / lives UI system
- Audio manager with SFX and background music
- AdMob integration for monetization
- Main menu + game over screens

```
Assets/Scripts/
├── GameManager.cs       # Core game loop
├── FruitSpawner.cs      # Spawn logic & difficulty scaling
├── FruitSlicer.cs       # Touch input & slice detection
├── Fruit.cs             # Fruit behaviour & physics
├── Bomb.cs              # Bomb logic & game over trigger
├── ComboSystem.cs       # Combo tracking & multipliers
├── HeartUI.cs           # Lives display
├── AudioManager.cs      # SFX & music
├── ScorePopupAnimation.cs  # Floating score text
└── MainMenuController.cs   # Menu navigation
```

**Stack:** Unity 6.3 LTS · C# · Android SDK · AdMob  
**Platform:** Android  
**Status:** `in development` · pre-release

---

### ⚪ More Coming Soon
> The lab is always building. Follow the org to stay updated.

We ship new tools and experiments regularly. Some are client work that gets open-sourced, some are internal tools we decide to publish. Watch this org to catch them when they drop.

---

## `$ cat stack.json`

```json
{
  "languages":   ["C#", "JavaScript", "TypeScript", "Python", "Bash"],
  "mobile":      ["Unity 6.3", "React Native", "Android SDK"],
  "backend":     ["Node.js", "Express", "PostgreSQL", "Redis"],
  "ai":          ["Claude Sonnet", "GPT-4o", "LangChain", "n8n"],
  "devops":      ["Docker", "Nginx", "VPS (Contabo)", "GitHub Actions"],
  "tools":       ["Claude Code", "VS Code", "GitHub Desktop", "Obsidian"]
}
```

---

## `$ cat stats.txt`

```
Open Source Projects  →  6
Contributors          →  12
GitHub Stars          →  340+
Countries             →  6
Founded               →  2024
Company               →  Dedu LTD
```

---

## `$ cat philosophy.md`

We don't do retainers, sprints-for-the-sake-of-sprints, or bloated teams.

We do:
- **Ship fast** — working software over perfect software
- **Own the problem** — we treat every client project like our own product
- **Stay lean** — small team, high output, no fluff
- **Build in public** — if we make something useful, we open-source it

---

## `$ git log --oneline infrastructure`

```
vps      Ubuntu 24 · Contabo · 100GB NVMe
nginx    Docker · SSL via Let's Encrypt (Certbot)
n8n      Self-hosted · n8n.iaro.net
ai       Claude Code v2.1.177 · agent-skills plugin
         8 skills · 10 autonomous agents
```

---

## `$ ./contact.sh`

Got a project? We'd love to hear about it.

| Channel | Link |
|---|---|
| 🌐 Website | [iaro.net](https://iaro.net) |
| 📬 Email | [info@iaro.net](mailto:info@iaro.net) |
| 🐙 GitHub | [github.com/iaro-labs](https://github.com/iaro-labs) |
| 💬 Start a project | [iaro.net/contact.html](https://iaro.net/contact.html) |

---

<div align="center">

```
© 2026 Dedu LTD · iaro.net · MIT License
```

*Small team. Real software. No fluff.*

</div>
