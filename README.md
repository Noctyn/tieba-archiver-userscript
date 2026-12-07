# 贴吧存档助手（TiebaArchiver 浏览器版）

用于抓取百度贴吧帖子全部楼层与楼中楼的浏览器用户脚本。在贴吧帖子页点击「导出」按钮，即可通过客户端 Protobuf 接口抓取主题帖、全部楼层与楼中楼，导出为完整 JSON 或适合 AI / 大模型分析的低 Token Lite 文本。

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/Noctyn/tieba-archiver-userscript?style=flat-square)](https://github.com/Noctyn/tieba-archiver-userscript/releases) [![GitHub Repo stars](https://img.shields.io/github/stars/Noctyn/tieba-archiver-userscript?style=flat-square)](https://github.com/Noctyn/tieba-archiver-userscript) [![GitHub repo size](https://img.shields.io/github/repo-size/Noctyn/tieba-archiver-userscript?style=flat-square)](https://github.com/Noctyn/tieba-archiver-userscript) [![GitHub last commit](https://img.shields.io/github/last-commit/Noctyn/tieba-archiver-userscript?style=flat-square)](https://github.com/Noctyn/tieba-archiver-userscript) [![GitHub license](https://img.shields.io/github/license/Noctyn/tieba-archiver-userscript?style=flat-square)](https://github.com/Noctyn/tieba-archiver-userscript/blob/main/LICENSE) [![GitHub top language](https://img.shields.io/github/languages/top/Noctyn/tieba-archiver-userscript?style=flat-square)](https://github.com/Noctyn/tieba-archiver-userscript)

---

## 功能特性

- **完整结构抓取**：采用与 TiebaArchiver 相同的客户端 Protobuf 接口（`302001` / `302002`），抓取主题帖、全部楼层与楼中楼，并统一将楼中楼按时间正序排列。
- **两种导出格式 & 单次抓取复用**：支持导出完整 **JSON**（与 TiebaArchiver 数据结构对应）或低 Token 的 **Lite 1.2 纯文本**（适合直接喂给 AI / 大模型分析与总结）；抓取完成后切换格式可直接下载另一种格式，无需重新抓取。
- **Lite 1.2 AI 分析优化**：表头汇总楼主信息、热度（浏览 / 赞踩 / 分享）、存活楼层与缺失楼号（`missing=`）及抓取失败页（`failed_pages=`）；正文采用 `[OP]` / `@[OP]` 缩写、本吧等级 `[LvN]`、全帖用户表回填 IP 属地、`+赞/-踩`、分割线 `[line]` 与短哈希图片去重 `[img:id]`、同年份省略及签名档首次保留。
- **灵活控制与容错**：支持调整并发请求数（1–6，默认 3）与页数上限（提供「全部 / 10 页 / 50 页」快捷预设）、失败自动重试、大帖随时取消并保留已抓取部分（含首页内联楼中楼）；抓取期间可关闭面板，导航栏按钮会以进度条形式显示实时进度。
- **零依赖单文件 & 多入口**：无需编译构建即可安装；自动注入贴吧顶部导航栏（未找到时降级为右下角悬浮按钮），并注册脚本管理器菜单命令（「打开导出面板」「抓取当前帖子」）。

---

## 安装

请先在浏览器中安装用户脚本管理器：[Tampermonkey](https://www.tampermonkey.net/)（推荐）或 [Violentmonkey](https://violentmonkey.github.io/)。

随后通过以下任一方式安装：

- **GitHub Raw 一键安装直链**：[点击安装 `tieba-archiver.user.js`](https://raw.githubusercontent.com/Noctyn/tieba-archiver-userscript/main/tieba-archiver.user.js)
  - 脚本已配置 `@updateURL` 与 `@downloadURL`，安装后支持在脚本管理器中自动检查更新。
- **GitHub Releases 下载**：前往 [Releases 页面](https://github.com/Noctyn/tieba-archiver-userscript/releases) 下载对应版本的脚本文件并导入脚本管理器。

---

## 使用说明

1. 登录 [百度贴吧](https://tieba.baidu.com/) 后，打开任意帖子页（`https://tieba.baidu.com/p/*`）。
2. 点击顶部导航栏中的「导出」按钮打开控制面板（若未找到顶栏，8 秒后会自动在右下角显示悬浮入口，也可通过脚本管理器扩展菜单打开）。
3. 选择导出格式：
   - **完整 JSON**：保留全部字段与元数据。
   - **Lite 文本**：精简格式、低 Token 消耗，适合 AI 分析。
4. 按需点击「设置」调整并发请求数（默认 `3`）与页数上限（`0` 表示抓取全部），配置会自动持久化保存。
5. 点击「开始抓取」，抓取完成后将自动下载对应文件。

> **提示**：大帖抓取过程中可随时点击「取消」，已抓到的数据（包括首页内联楼中楼）仍可点击下载；抓取完成后切换导出格式，可直接下载另一种格式而无需重复请求。

---

## 导出格式说明

### 完整 JSON

导出单个 `.json` 文件，结构对应原版 TiebaArchiver 的 `threads/<tid>/` 目录数据，不下载图片/视频/语音/头像本体，仅保留原始链接与元数据：

- `scrape_info`：包含 `main_thread`、抓取时间（`create_time` / `update_time`）、`scraper_version` 与 `scrape_records`（记录并发配置、抓取页数、楼层/楼中楼/用户统计、`failed_pages` 与错误摘要）。
- `threads[0]`：包含 `tid`、`forum`（贴吧元信息）、`thread`（主题帖信息）、`users`（去重后的用户表）以及 `posts`（按楼层排序的楼层列表，每层下嵌套按时间正序排列的 `comments` 楼中楼）。

### Lite 1.2 文本

导出 `.txt` 文件，面向大模型上下文压缩设计：

- **表头行**：`LITE 1.2|tid=...|forum=...|title=...|op=楼主名[Lv,属地]|created=...|tz=+08|...`（按需包含 `views`、`likes`、`shares`、`floors`、`replies`、`missing`、`partial`、`failed_pages`、`errors`）。
- **格式说明行**：紧随表头提供字段解码说明，方便 AI 直接理解每列含义。
- **楼层与楼中楼行**：
  - 楼层：`#floor|user|time|ip|likes|text`
  - 楼中楼：`>n|user|time|ip|likes|to|text`

示例片段：

```text
LITE 1.2|tid=1234567890|forum=示例吧|title=帖子标题|op=楼主昵称[Lv10,广东]|created=2026-10-01 12:00|tz=+08|views=1200|likes=+15/-1|floors=2(max:3)|replies=1|missing=2
format: #floor|user|time|ip|likes|text ; >n|user|time|ip|likes|to|text ...

#1|[OP]|10-01 12:00|广东|+5|主楼正文内容 [img:a1b2c3]
#3|路人甲[Lv6]|10-01 12:05|江苏|-|三楼回复 [line]
>1|[OP]|10-01 12:08|广东|+1|@路人甲|回复楼中楼内容
```

---

## 更新日志

- **v1.6.0（Lite 1.2）**
  - 表头新增 `op=楼主名[Lv,属地]` 及主帖热度 `views` / `likes(+赞/-踩)` / `shares`。
  - 用户名后附本吧等级 `[LvN]`；楼主发言统一写 `[OP]`，回复楼主写 `@[OP]`。
  - IP 属地统一从全帖用户表回填，补全楼中楼缺失的属地信息。
  - 区分分割线 `[line]` 与正常图片 `[img:短哈希]`（`cdnSrc` 缺失时回退原图地址）；省略同年份日期前缀；同一用户的签名档仅首次保留 `[sign:…]`。
  - 补充脚本 `@updateURL` / `@downloadURL` / `@license` 等自动更新与元信息。
- **v1.5.0（Lite 1.1）**
  - 统一 JSON 与 Lite 中楼中楼按时间正序排列，修复首页内联楼中楼按赞排序导致时间线错乱的问题。
  - Lite 表头增加缺失楼号 `missing=` 与抓取失败页 `failed_pages=` 区分；楼中楼增加序号与点赞数。

---

## 免责声明

1. 本项目仅供个人学习、资料存档与技术研究使用，请勿用于任何商业或非法用途。
2. 使用本脚本时请遵守百度贴吧用户协议及相关法律法规，合理设置并发数，避免高频抓取触发风控或账号限制。
