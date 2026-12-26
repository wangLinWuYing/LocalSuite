# 素序 · SuSuite — macOS 本地原生个人效率生态

> **零第三方依赖 · 纯原生 Swift / AppKit / SwiftUI · 100% 本地隐私 · 单品独立、合体增效**
>
> 🌐 **官网门户**：[https://wanglinwuying.github.io/LocalSuite/](https://wanglinwuying.github.io/LocalSuite/) · 📐 **协议规范**：[PROTOCOL.md](PROTOCOL.md)

「素序 · SuSuite」（仓库 `LocalSuite`）由四款独立 macOS 原生应用组成，采用统一的**素瓷底色 + 墨炭主体 + 东方矿物釉点缀色**（青金蓝 / 琥珀柿 / 朱砂红 / 松烟青）设计语言，完整覆盖知识工作者与长篇创作者每天的四个核心环节：**捕获素材 → 规划与专注 → 深度创作与交稿 → 节奏观测与复盘**。

```mermaid
flowchart LR
    CS["ClipStack<br/>捕获与素材库"]
    CT["CalendarTodo<br/>日程 · 待办 · 专注"]
    MW["MarkWrite<br/>长篇创作 · 排版交稿"]
    AL["ActivityLogger<br/>无感节奏 · 加密复盘"]

    CS -- "⌘K 转待办 (calendartodo://)" --> CT
    CS -- "⌘K 送入素材箱 (markwrite://)" --> MW
    CT -- "会前/专注自动隐身 (DistributedNotification)" --> CS
    CT -- "专注结束自动记项目 (DistributedNotification)" --> AL
    CT -- "三合一周报直出并打开 (markwrite://)" --> MW
    MW -- "脱敏写作字数快照 (widget-snapshot.json)" --> CT
    MW -- "脱敏写作里程碑 (DistributedNotification)" --> AL
    AL -- "7 天活跃与专注块叠加 (widget-snapshot.json)" --> CT
```

---

## 四款单品定位

| 应用 | 环节 | 标志点缀色 | 核心职责 | 入口与协议 |
| --- | --- | --- | --- | --- |
| **ClipStack** | 捕获（Capture） | 青金蓝 `#1D6FE2` | 剪贴板历史、SQLite FTS5、离线 OCR、粘贴栈、屏幕贴图、加密保险箱 | `clipstack://` · `AppIntents` · Widget |
| **CalendarTodo** | 规划与执行（Plan & Focus） | 琥珀柿 `#DF6B27` | 边缘日程与待办驾驶舱、会前强提醒、智能空档、番茄钟雨声白噪音 | `calendartodo://` · `AppIntents` · Widget |
| **MarkWrite** | 深度产出（Create & Publish） | 朱砂红 `#C83C2E` | 中文长篇 Markdown 写作、多章工作区、跨章检索、EPUB/PDF/Word 交稿 | `markwrite://` · CLI (`--render`, `--export-epub`) |
| **ActivityLogger** | 观测与复盘（Observe & Reflect） | 松烟青 `#1E8C76` | 纯本地 AES-GCM 加密节奏记录、专注块识别、52 周热力图、本机 AI 复盘 | `activitylogger://` · `AppIntents` · Snapshot |

---

## 设计原则（生态红线）

1. **单品 100% 独立可用**：四款应用互不强依赖。只装其中任意一款都干净轻盈、绝无冗余弹窗或强制绑定。
2. **渐进增强（Progressive Enhancement）**：检测到兄弟应用已安装或开启联动开关时，跨应用能力自动点亮；未安装时保持静默。
3. **零常驻守护进程**：不引入第 5 个后台常驻服务，全部复用 macOS 原生能力（URL Scheme、`DistributedNotificationCenter`、`0o600` 只读聚合快照、`AppIntents`）。
4. **隐私边界不可突破**：
   - ActivityLogger 的 `.al2` 加密日志与备注正文永不外泄；
   - ClipStack 的加密保险箱（Vault）与阅后即焚条目永不进入跨应用快照或快捷外发；
   - MarkWrite 的稿件正文永不进入跨应用快照，仅共享脱敏的字数与工作区统计。

---

## 已打通的核心联动场景（v1.0）

- **剪贴板直达待办**：在 ClipStack 任意非加密记录按 `⌘K` →「发送到 CalendarTodo 待办」，自动调起 NLP 时间与优先级解析。
- **剪贴板直达 MarkWrite 素材箱**：在 ClipStack 任意非加密记录（含截图与 OCR 文字）按 `⌘K` →「发送到 MarkWrite 素材箱」，自动附来源 App 与时间戳写入 `素材收集.md` 并拉起 MarkWrite。
- **开会共享屏幕防社死**：CalendarTodo 会前强提醒触发时广播会议开始事件，ClipStack（开启开关后）自动进入隐身暂停监听模式，避免投屏/录屏时意外记录或暴露敏感剪贴板。
- **专注番茄钟自动记项目**：CalendarTodo 番茄钟开始与完成时广播专注事件；ActivityLogger 自动将完成的专注时段以项目工时记入本地加密日志，MarkWrite 可选自动切入专注模式。
- **三合一复盘周报直出**：CalendarTodo「7 天时间洞察」融合 **CalendarTodo（日程/专注/待办）+ ActivityLogger（7 天活跃与专注块）+ MarkWrite（当日写作产出）**，一键写入 Markdown 周报并通过 `markwrite://open` 直接在 MarkWrite 中打开润色。
- **跨应用外观联动**：在任意一款应用中切换「浅色 / 深色 / 跟随系统」，其余三款同步切换主题明暗，同时各自保留专属矿物釉点缀色。

---

## 一键安装（Homebrew Tap）

四款应用共享同一个 Homebrew Tap（`wangLinWuYing/tap`），可按需单装，也可一次装齐：

```bash
brew tap wangLinWuYing/tap

# 按需安装
brew install --cask wangLinWuYing/tap/clipstack
brew install --cask wangLinWuYing/tap/calendartodo
brew install --cask wangLinWuYing/tap/markwrite
brew install --cask wangLinWuYing/tap/activitylogger
```

---

## 文档导航

- [跨应用本地联动协议规范 v1（PROTOCOL.md）](PROTOCOL.md)
