<div align="center">
  <a href="https://blog.hotaron.top/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
      <img alt="Tsukumi — Coding @ USTC" src="./assets/header-dark.svg" width="100%" />
    </picture>
  </a>
</div>

<div align="center">
  <a href="https://blog.hotaron.top/"><img src="https://img.shields.io/badge/Blog-blog.hotaron.top-0d9488?style=flat-square&logo=astro&logoColor=81D8D0&labelColor=1f2937" alt="Blog" /></a>
  <a href="https://keyboard.hotaron.top/"><img src="https://img.shields.io/badge/Showcase-keyboard.hotaron.top-2563eb?style=flat-square&logo=googlechrome&logoColor=7aa2f7&labelColor=1f2937" alt="AULA Neos75 Screen" /></a>
  <a href="https://github.com/Tsukumi233?tab=repositories"><img src="https://img.shields.io/badge/Base-Coding%20%40%20USTC-7c3aed?style=flat-square&logo=gnubash&logoColor=c099ff&labelColor=1f2937" alt="Coding @ USTC" /></a>
  <a href="https://github.com/Tsukumi233?tab=followers"><img src="https://img.shields.io/github/followers/Tsukumi233?style=flat-square&label=Followers&color=0d9488&labelColor=1f2937" alt="Followers" /></a>
</div>

---

### `01` · `Tsukumi.kt`

```kotlin
data class Tsukumi(
    val handle: String = "Tsukumi233",
    val base: String = "Coding @ USTC",
    val blog: String = "https://blog.hotaron.top",
    val spoken: List<String> = listOf("zh_CN", "en_US"),
    val stack: List<String> = listOf("Python", "TypeScript", "Kotlin", "C / C++", "Rust", "Lua"),
    val building: List<String> = listOf(
        "AI Coding Agents & Reusable Agent Skills",
        "Hardware Peripherals & Desktop Tooling",
        "Open-Source Plugins & Community PRs"
    ),
    val motto: String = "Scratch my own itch, then open-source it cleanly."
) {
    fun sayHi() = println("Thanks for dropping by — always happy to chat about agents, hardware, or OSS!")
}

fun main() = Tsukumi().sayHi()
```

### `02` · Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Tsukumi233/aula-neos75-screen">aula-neos75-screen</a></b>&nbsp;
      <code>Python</code> <code>Hardware</code> <code>AI CLI</code><br/><br/>
      Open-source desktop controller for <b>AULA Neos75</b>: 480×360 live web screen rendering (RAM-only), 1:1 key/knob/RGB control, plus <code>neos75ctl</code> CLI &amp; AI Skill for hot-reloading custom widgets.<br/><br/>
      <sub><a href="https://keyboard.hotaron.top/">Website</a> · Windows &amp; macOS</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Tsukumi233/hotaru-code">hotaru-code</a></b>&nbsp;
      <code>Python</code> <code>AI Agent</code> <code>MCP</code><br/><br/>
      AI coding agent built from scratch with TUI, WebUI, and CLI interfaces — supporting multi-provider LLMs, 20+ built-in tools, MCP protocol extensions, permissions, and multi-agent orchestration.<br/><br/>
      <sub><a href="https://blog.hotaron.top/post/ji-lu-cong-ling-gou-jian-ai-coding-agent-hotaru-code/">Write-up</a> · <a href="https://deepwiki.com/Tsukumi233/hotaru-code">DeepWiki</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Tsukumi233/astrbot_plugin_group_context_flow">astrbot_plugin_group_context_flow</a></b>&nbsp;
      <code>Python</code> <code>AstrBot</code><br/><br/>
      Persistent incremental group-chat context flow plugin for <b>AstrBot</b> with per-conversation cursors, self-message filtering, and clean reset boundaries.<br/><br/>
      <sub>Part of 7 open-source AstrBot context &amp; search plugins</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Tsukumi233/subagent-skills">subagent-skills</a></b>&nbsp;
      <code>Python</code> <code>Agent Skills</code><br/><br/>
      Reusable <code>SKILL.md</code> skills for delegating work to local <b>OpenAI Codex CLI</b> (<code>codex-agent</code>) and <b>Claude Code</b> (<code>claude-agent</code>) as named native background sessions.<br/><br/>
      <sub>Inspect, attach, fork &amp; steer live delegated threads</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Tsukumi233/novelai-skills">novelai-skills</a></b>&nbsp;
      <code>Python</code> <code>Agent Skills</code><br/><br/>
      Agent Skill + single-file Python SDK/CLI for <b>NovelAI V5 / V4.5</b> — multi-character scenes, inpainting, PNG stealth-metadata reproduction, and a built-in free Opus quota guard.<br/><br/>
      <sub>Works with Claude Code, OpenCode &amp; SKILL.md agents</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Tsukumi233/send-to-koreader">send-to-koreader</a></b>&nbsp;
      <code>Java</code> <code>Lua</code> <code>WebDAV</code><br/><br/>
      Self-hosted "Send to Kindle" workflow for <b>KOReader</b>: zero-dependency Android share target (~25 KB APK) uploading to WebDAV + Lua auto-refresh patch for instant sync.<br/><br/>
      <sub>Android Share Target + KOReader User Patch</sub>
    </td>
  </tr>
</table>

> <sub>More tinkering: <a href="https://github.com/Tsukumi233/PBZRhythm"><b>PBZRhythm</b></a> (UE4SS rhythm-game parry timing overlay for <i>Phantom Blade Zero</i>) · <a href="https://github.com/Tsukumi233/astrbot_plugin_kimi_web_search"><b>astrbot_plugin_kimi_web_search</b></a> · <a href="https://github.com/Tsukumi233/Mono-Coin-3"><b>Mono-Coin-3</b></a></sub>

### `03` · Open Source Contributions

| Project | Domain | Selected Merged PRs |
| :--- | :--- | :--- |
| [**AstrBotDevs/AstrBot**](https://github.com/AstrBotDevs/AstrBot) | AI Agent Framework | Respect explicit Shipyard Neo profile config ([#8167](https://github.com/AstrBotDevs/AstrBot/pull/8167)) |
| [**farion1231/cc-switch**](https://github.com/farion1231/cc-switch) | AI CLI Desktop Suite | Support Codex `/responses/compact` routing ([#1194](https://github.com/farion1231/cc-switch/pull/1194)) |
| [**open-ani/animeko**](https://github.com/open-ani/animeko) | Kotlin/CMP Anime Client | Danmaku source management & time calibration ([#3480](https://github.com/open-ani/animeko/pull/3480)), episode player shortcut UX ([#3542](https://github.com/open-ani/animeko/pull/3542)) |
| [**Jac0b-Shi/OpenDS**](https://github.com/Jac0b-Shi/OpenDS) | DualSense BT→USB (Rust) | Reduce Bluetooth input & audio haptics latency, fix haptics consistency & stream reset ([#8](https://github.com/Jac0b-Shi/OpenDS/pull/8)) |
| [**KOReader Plugins**](https://github.com/dani84bs/AnnotationSync.koplugin) | E-Reader Ecosystem (Lua) | Non-blocking background sync ([AnnotationSync #108](https://github.com/dani84bs/AnnotationSync.koplugin/pull/108)), WebDAV relative URLs & module isolation ([RemoteLibrary #5](https://github.com/dani84bs/RemoteLibrary.koplugin/pull/5), [#7](https://github.com/dani84bs/RemoteLibrary.koplugin/pull/7)), font render fix ([bookshelf #502](https://github.com/AndyHazz/bookshelf.koplugin/pull/502)) |
| [**cosZone/astro-koharu**](https://github.com/cosZone/astro-koharu) | Astro Blog Theme | GPU-capable similarity generator ([#119](https://github.com/cosZone/astro-koharu/pull/119)), Waline emoji & config options ([#125](https://github.com/cosZone/astro-koharu/pull/125)) |

### `04` · Tech Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-1f2937?style=flat-square&logo=python&logoColor=3776AB) ![TypeScript](https://img.shields.io/badge/TypeScript-1f2937?style=flat-square&logo=typescript&logoColor=3178C6) ![Kotlin](https://img.shields.io/badge/Kotlin-1f2937?style=flat-square&logo=kotlin&logoColor=7F52FF) ![Rust](https://img.shields.io/badge/Rust-1f2937?style=flat-square&logo=rust&logoColor=DEA584) ![C](https://img.shields.io/badge/C-1f2937?style=flat-square&logo=c&logoColor=A8B9CC) ![C++](https://img.shields.io/badge/C++-1f2937?style=flat-square&logo=cplusplus&logoColor=00599C) ![Lua](https://img.shields.io/badge/Lua-1f2937?style=flat-square&logo=lua&logoColor=5E97F6) |
| **AI & Agents** | ![Claude](https://img.shields.io/badge/Claude_Code-1f2937?style=flat-square&logo=anthropic&logoColor=D97757) ![Codex](https://img.shields.io/badge/Codex_CLI-1f2937?style=flat-square&logo=gnubash&logoColor=81D8D0) ![MCP](https://img.shields.io/badge/MCP-1f2937?style=flat-square&logo=modelcontextprotocol&logoColor=81D8D0) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-1f2937?style=flat-square&logo=huggingface&logoColor=FFD21E) |
| **Platforms & Tools** | ![Git](https://img.shields.io/badge/Git-1f2937?style=flat-square&logo=git&logoColor=F05032) ![Linux](https://img.shields.io/badge/Linux-1f2937?style=flat-square&logo=linux&logoColor=FCC624) ![Docker](https://img.shields.io/badge/Docker-1f2937?style=flat-square&logo=docker&logoColor=2496ED) ![Astro](https://img.shields.io/badge/Astro-1f2937?style=flat-square&logo=astro&logoColor=FF5D01) ![Android](https://img.shields.io/badge/Android-1f2937?style=flat-square&logo=android&logoColor=3DDC84) |
