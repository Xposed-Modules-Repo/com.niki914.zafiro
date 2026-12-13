# Zafiro

> [!IMPORTANT]
> 本项目源码位于 **[niki914/zafiro](https://github.com/niki914/zafiro)**，功能与文档请前往主仓库。
>
> Source lives at **[niki914/zafiro](https://github.com/niki914/zafiro)** — features and docs are in the main repo.

<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/com.niki914.zafiro/releases/latest">
    <img src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/com.niki914.zafiro?color=a1168e&include_prereleases&logo=github&style=for-the-badge&labelColor=700f63" alt="release"/>
  </a>
  <a href="https://github.com/Xposed-Modules-Repo/com.niki914.zafiro/releases">
    <img src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/com.niki914.zafiro/total?color=ff9500&style=for-the-badge&logo=github&labelColor=a6660d" alt="downloads"/>
  </a>
  <a href="https://github.com/Xposed-Modules-Repo/com.niki914.zafiro/stargazers">
    <img src="https://img.shields.io/github/stars/Xposed-Modules-Repo/com.niki914.zafiro?color=ffff00&style=for-the-badge&labelColor=a1a116&logo=github" alt="stars"/>
  </a>
  <a href="https://deepwiki.com/niki914/zafiro">
    <img src="https://img.shields.io/badge/Ask-DeepWiki-2563EB?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0xIDE3aC0ydi0yaDJ2MnptMi4wNy03Ljc1bC0uOS45MkMxMy40NSAxMi45IDEzIDEzLjUgMTMgMTV2MWgtMnYtMWMwLTEuMS40NS0yLjEgMS4wNy0yLjczbDEuMi0xLjJjLjM3LS4zNi41OS0uODYuNTktMS40MSA0IDAtMS43OS0xLjc5LTQuMTRzLTMuOTUgMS41MS00LjA4IDMuNTloLTEuOTRDNS4yIDcgOC4yNCA1IDEyIDVzNi45OCAyLjggNyA2YzAgMS4xMy0uNDUgMi4xNi0xLjkzIDMuMjV6Ii8+PC9zdmc+&labelColor=1d4ed8" alt="Ask DeepWiki"/>
  </a>
  <br/>
  <img src="https://img.shields.io/badge/Kotlin-110.9k-a503fc?logo=kotlin&logoColor=white&style=for-the-badge&labelColor=6b02a3" alt="kotlin lines"/>
  <a href="https://app.codacy.com/gh/niki914/zafiro/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade">
    <img src="https://img.shields.io/badge/Codacy-Grade%20A-50f270?style=for-the-badge&logo=codacy&logoColor=white&labelColor=07ab4e" alt="Codacy"/>
  </a>
</p>

**演示视频 / Demo**

https://github.com/user-attachments/assets/e82f2546-9120-47f5-b40c-908c3c6e6f5b

<table align="center">
<tr>
<tr>
<td align="center"><img src="https://github.com/Xposed-Modules-Repo/com.niki914.zafiro/blob/main/res/breeno_takeover__mcp.gif?raw=true" alt="Breeno takeover demo" width="135" height="300"/></td>
<td align="center"><img src="https://github.com/Xposed-Modules-Repo/com.niki914.zafiro/blob/main/res/hyper_takeover__intro.gif?raw=true" alt="XiaoAi takeover demo" width="135" height="300"/></td>
</tr>
<tr>
<td align="center">Breeno Takeover</td>
<td align="center">XiaoAi Takeover</td>
</tr>
</tr>
</table>

Zafiro 是运行在 Android 上的智能 BYOK Agent。

它可以通过 Phone-Use 跨应用操控手机，打开应用、点按滑动、输入文字，替你完成任务。完整支持 Skills、MCP 和记忆，原生运行 Shell 与 Python 3，并自行封装工具实现网络搜索、文件下载和网页阅读。还能通过 SSH 连接你的远程开发机。

它甚至能为你的 App 编写 Xposed 代码并立即生效。动态 Hook 需要 Root。通过 LSPosed 接管小布助手，唤醒后由 Zafiro 回答。设备不支持接管时，内置对话界面同样可用，Agent 能力完整保留。

Zafiro is an intelligent BYOK Agent on Android.

It performs tasks across apps through Phone-Use, opening apps, tapping and swiping, and typing for you. It fully supports Skills, MCP, and memory, runs Shell and Python 3 natively, and wraps its own tools for web search, file downloads, and page reading. It can also connect to your remote dev machine over SSH.

It can even write Xposed code for your apps and see it take effect immediately. Dynamic Hooks require Root. It takes over Breeno through LSPosed and answers when you wake it. No takeover on your device? The built-in chat still gives you the full Agent.

- 源码 / Source: [niki914/zafiro](https://github.com/niki914/zafiro)
- 下载 / Download: [Releases](https://github.com/Xposed-Modules-Repo/com.niki914.zafiro/releases/latest)
- 交流群 / Community: [Telegram](https://t.me/+ZPX2xtSl6RwyZGNl)
- 旧版源码 / Legacy source: [breeno-source-changer](https://github.com/Xposed-Modules-Repo/com.niki914.zafiro/tree/breeno-source-changer)
