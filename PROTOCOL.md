# 素序 · SuSuite 跨应用本地联动协议规范（v1）

本规范定义「素序 · SuSuite」旗下 `ClipStack`、`CalendarTodo`、`MarkWrite`、`ActivityLogger` 四款 macOS 原生应用之间的轻量本地通信契约。所有通道均基于 macOS 原生框架实现，**零第三方依赖、零网络通信、零后台常驻守护进程**。

---

## 1. URL Scheme 矩阵（点对点动作调用）

### 1.1 `clipstack://`
| URL | 说明 | 参数 |
| --- | --- | --- |
| `clipstack://open` | 打开双栏历史管理窗口 | 无 |
| `clipstack://quick` | 切换快速粘贴浮窗 | 无 |
| `clipstack://search?q=...` | 打开历史并搜索关键词 | `q` / `query` |
| `clipstack://copy?id=<UUID>` | 静默复制指定非加密条目 | `id` |
| `clipstack://paste-next` | 粘贴栈出栈粘贴下一条 | 无 |
| `clipstack://pause?minutes=30` | 进入隐身暂停监听模式 | `minutes`（可选，省略表示手动恢复前一直暂停） |
| `clipstack://resume` | 恢复剪贴板监听 | 无 |
| `clipstack://save-snippet?text=...&alias=...&group=...` | 保存一段文本为常用短语（供 MarkWrite 等外部应用收藏句段） | `text`（必填），`alias`、`group`（可选） |
| `clipstack://insights` / `clipstack://settings` | 打开洞察 / 设置窗口 | 无 |

### 1.2 `calendartodo://`
| URL | 说明 | 参数 |
| --- | --- | --- |
| `calendartodo://today` / `upcoming` / `todos` | 打开面板并切到指定分页 | 无 |
| `calendartodo://insights` / `settings` | 打开 7 天时间洞察 / 设置 | 无 |
| `calendartodo://add?title=...` | 新增待办并运行中英 NLP 时间/优先级解析 | `title` 或 `text` |
| `calendartodo://toggle?id=<UUID>` | 勾选/取消完成指定待办 | `id` |
| `calendartodo://focus?id=<UUID>&minutes=25` | 对指定待办开启专注番茄钟 | `id`，`minutes`（1–120，默认 25） |

### 1.3 `markwrite://`
| URL | 说明 | 参数 |
| --- | --- | --- |
| `markwrite://open?path=<absPath>&line=<N>` | 在 MarkWrite 中打开指定 Markdown 文件（可选定位行号） | `path`（支持 `~` 展开），`line`（可选，1-based） |
| `markwrite://append?text=<content>&image=<absPath>&file=<absPath>&source=<app>` | 向指定文件或当前工作区 `素材收集.md` 追加一段带时间戳的素材块并打开展示；若传 `image`，自动将截图落盘至同级 `assets/` 并插入 Markdown 图片与 OCR 引文 | `text` 与 `image` 至少提供一个；`file`（可选，默认 `素材收集.md`）；`source`（可选来源标注） |
| `markwrite://focus?enabled=1` | 切换当前活动窗口的专注模式 | `enabled`（`1`/`true` 或 `0`/`false`，省略则切换） |

### 1.4 `activitylogger://`
| URL | 说明 | 参数 |
| --- | --- | --- |
| `activitylogger://dashboard` | 打开并前置「活动中心」窗口 | 无 |
| `activitylogger://log?project=<name>&minutes=<N>&note=<text>` | 向本地加密日志写入一笔项目用时记录（与 `LogProjectTimeIntent` 同等校验） | `project`（1–80 字符），`minutes`（0–1440，默认 0），`note`（可选，≤ 4000 字符） |

---

## 2. 实时事件总线（`DistributedNotificationCenter`）

所有实时广播使用 `DistributedNotificationCenter.default()`，且**严禁在 `userInfo` 中包含敏感正文、密码或加密内容**。

| 通知名称 | 发送方 | 接收方与行为（均为用户可控开关） | `userInfo` 字段 |
| --- | --- | --- | --- |
| `com.wanglinwuying.suite.focus.started` | CalendarTodo | MarkWrite（可选进入专注模式）<br/>ClipStack（可选静音暂停） | `project: String`, `minutes: Int`, `source: "CalendarTodo"` |
| `com.wanglinwuying.suite.focus.ended` | CalendarTodo | ActivityLogger（可选将已完成专注段写入加密项目用时）<br/>MarkWrite（可选退出联动专注） | `project: String`, `elapsedSeconds: Int`, `completed: Bool`, `source: "CalendarTodo"` |
| `com.wanglinwuying.suite.meeting.starting` | CalendarTodo | ClipStack（可选自动开启隐身暂停监听防共享屏幕社死） | `title: String`, `minutesUntilStart: Int`, `durationMinutes: Int`, `source: "CalendarTodo"` |
| `com.wanglinwuying.suite.writing.milestone` | MarkWrite | ActivityLogger（可选自动记一笔写作里程碑，不含正文） | `project: String`, `wordsDelta: Int`, `totalWords: Int`, `minutes: Int`, `source: "MarkWrite"` |
| `com.wanglinwuying.suite.appearance.changed` | 任意一款应用 | 其余三款应用（开启「跟随生态切换浅色 / 深色」后即时同步外观，且各自保留专属矿物点缀色） | `mode: "system" \| "light" \| "dark"`, `source: String` |

> 注意：`DistributedNotificationCenter` 的 `userInfo` 只传递基础 PropertyList 类型（`String`、`Int`、`Bool`），并搭配 `deliverImmediately: true` 确保低延迟投递。

---

## 3. 只读聚合快照（`0o600` JSON Snapshots）

各应用将**脱敏后的只读聚合摘要**写入各自 `~/Library/Application Support/<App>/widget-snapshot.json`（目录权限 `0o700`，文件权限 `0o600`），供桌面小组件与兄弟应用零开销读取：

| 应用 | 快照路径 | 核心脱敏字段 | 隐私红线 |
| --- | --- | --- | --- |
| **ActivityLogger** | `~/Library/Application Support/ActivityLogger/widget-snapshot.json` | `version`, `updatedAt`, `today`, `operations`, `activeSeconds`, `focusBlockCount`, `focusSeconds`, `topCategories`, `last7Days`, `hourlyActiveMinutes`（24 小时脱敏活跃分钟数） | 不含备注正文、不含原始事件；默认关闭，用户显式开启 |
| **ClipStack** | `~/Library/Application Support/ClipStack/widget-snapshot.json` | `items: [{ kindRaw, preview, alias }]` | 不含加密保险箱条目、不含阅后即焚条目 |
| **CalendarTodo** | `~/Library/Application Support/CalendarTodo/widget-snapshot.json` | 日程与待办摘要 | 仅本地当前账户可见 |
| **MarkWrite** | `~/Library/Application Support/墨写/widget-snapshot.json`（保留历史路径兼容） | `version`, `updatedAt`, `today`, `workspaceName`, `activeDocumentName`, `todayWordsDelta`, `activeDocumentWords`, `writingMinutes` | **绝不包含任何稿件正文或文件路径私密段落** |

---

## 4. 状态检测约定

任意应用在「生态联动」设置页展示兄弟应用连接状态时，遵循轻量只读检测（不拉起对方进程）：
- **已安装检测**：`NSWorkspace.shared.urlForApplication(withBundleIdentifier:)` 或检查对应 URL Scheme 是否有处理器（`NSWorkspace.shared.urlForApplication(toOpen: URL(string: "<scheme>://")!)`）。
- **快照已连接检测**：检查对应 `widget-snapshot.json` 是否存在且可正常解码。
