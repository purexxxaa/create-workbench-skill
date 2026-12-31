<div align="center">

<h1>create-workbench</h1>

<p><strong>一个 AI agent 技能（skill）</strong>：让 agent 生成、验证和修改可交互的个人工作台首页，附带温暖清爽风格的单文件模板。</p>

<p><strong>简体中文</strong> | <a href="README.md">English</a></p>

</div>

## 目录

- [项目介绍](#项目介绍)
- [它能做什么](#它能做什么)
- [特性](#特性)
- [目录结构](#目录结构)
- [用法](#用法)
- [设计理念](#设计理念)
- [许可](#许可)

---

## 项目介绍

`create-workbench` 是一个供 AI agent 使用的 skill。当用户想要一个可交互的个人工作台首页（看板、记录工具、需要外部数据和定时任务的小应用）时，agent 依据本 skill 的触发条件、硬约束和设计规范，在用户的个人空间里生成、验证或修改对应的首页文件，并在完成后如实说明哪些能力尚未验证。

仓库提供两部分内容：skill 本体和可直接使用的最小模板。模板不是装饰性的参考——agent 新建工作台时先读模板，照它的区块结构起步，只改标题、业务字段和上下文来源，不重排结构。此外 `create-workbench/references/` 提供进阶参考：多部门管理台（部门卡片 + 任务看板 + 总览统计）的参考文档 `multi-department.md` 与成品示例 `department-workbench.html`，复杂需求先读参考再照示例结构起步。

---

## 它能做什么

| 场景 | 形态 | 说明 |
|---|---|---|
| ⏰ 打卡 / 提醒 | 定时任务 | 通过 `schedule` 新增定时任务：可以是 agent 定时执行任务，也可以是提醒（如「每天 20:00 记录今天的页数」），由用户在页面点击创建并经宿主确认，任务由服务端运行 |
| 🗂️ 多部门看板 | 部门卡片 + 任务看板 + 总览统计 | 进阶参考模式：部门卡片、任务按待办 / 进行中 / 已完成三列流转、部门筛选与逾期标记，总览展示部门数、任务总数、完成率、逾期数；见 `references/multi-department.md` |
| 📝 记录工具 | 最小模板 | 最小模板自带的起步形态：记录列表增删（`load` / `save` 持久化，单次保存最多 64 KiB）、agent 分析区（运行 / 每 2 秒轮询 / 停止 / 5 分钟超时）、状态提示条（成功 / 失败 / 冲突三态） |

---

## 特性

| 特性 | 说明 |
|---|---|
| 🛠️ **生成、验证、修改** | 面向完整的首页生命周期——新建时照模板起步，一次写入后读回核对关键交互，修改时保留原有功能、记录结构和用户修改 |
| 🔌 **宿主接口抽象** | 页面通过宿主注入的 `window.suiseek` 与外界交互——`agent`（让 agent 执行任务）、`load` / `save`（数据持久化）、`connector`（只读连接器）、`schedule`（定时任务） |
| 📡 **连接器支持** | 只读连接器（github_repos、github_issues、drive_list、calendar_list、gmail_search），用户主动点击后请求，宿主逐次确认，不接触令牌或密码 |
| ⏱️ **轮询超时规则** | agent 任务每 2 秒轮询一次，最多等待 5 分钟；超时后停止轮询但保留任务 id，可继续调用停止接口，不自动清空、不自动重跑 |
| 🧬 **数据迁移规则** | 结构演进时先兼容读、再写，缺字段补默认值，不认识的旧字段原样保留，不要求用户清空数据 |
| 🛡️ **审批与安全** | 页面不依赖外链、网络、弹窗或本地存储；外部文本一律用 `textContent` 注入；不虚构已连接、已执行、已保存或真实业务数据；保存冲突时提示用户刷新，不强行覆盖 |
| 📄 **单文件输出** | 内联 CSS 和原生 JavaScript，输出单个 UTF-8 HTML 文件（最多 200000 字节），手机和宽屏均能操作 |

---

## 目录结构

```text
opensource/
├── LICENSE                          # MIT 许可证
├── README.md
└── create-workbench/
    ├── SKILL.md                     # skill 本体
    ├── workbench-template.html      # 温暖清爽风单文件模板
    └── references/
        ├── multi-department.md      # 多部门管理台参考文档
        └── department-workbench.html # 多部门管理台成品示例
```

### SKILL.md 包含什么

- 触发条件与硬约束（只读写本轮指定文件、单文件输出、读回核对）
- 宿主运行接口 `window.suiseek`：`agent.run` / `agent.status` / `agent.stop` / `agent.list`、`load` / `save`、`connector`、`schedule`
- 连接器清单、参数和返回结构示例（渲染必须容错）
- 轮询超时规则与数据迁移规则
- 设计规范（温暖清爽风的颜色、卡片、间距、字体、响应式、空状态、错误反馈）
- 最小模板骨架：HTML 结构、CSS 变量（换主题只改这里）、JS 区块划分

### 最小模板

`create-workbench/workbench-template.html` 是可直接使用的单文件模板，包含：记录列表（`load` / `save` 持久化）、agent 分析区（运行 / 每 2 秒轮询 / 停止 / 5 分钟超时 / 拒绝授权后恢复）、状态提示条（成功 / 失败 / 冲突三态）。无外链、无 localStorage，外部文本一律 `textContent` 注入；各区块带「给模型」注释。

### 进阶参考

`create-workbench/references/` 是多部门管理台的进阶参考：`multi-department.md` 说明何时用多部门模式（部门卡片 + 任务看板 + 总览统计）、数据结构（depts / tasks / analysis）、每部门 agent 分析的调用方式、筛选与逾期规则、单人模拟多部门的边界，以及照示例改名换字段的步骤；`department-workbench.html` 是对应的成品示例，复杂需求先读参考再照它的区块结构起步。

---

## 用法

1. **放入技能目录**：把 `create-workbench/` 目录放进你的 agent 技能目录。

2. **宿主注入接口**：宿主需向页面注入 `window.suiseek` 接口，各接口的行为、参数和错误约定见 `create-workbench/SKILL.md`「运行接口」一节。

   ```js
   window.suiseek = {
     load,      // 读取本工作台的服务端 JSON（首次为 null）
     save,      // 保存整个 JSON（最多 64 KiB）
     agent,     // agent.run / agent.status / agent.stop / agent.list
     connector, // 只读连接器
     schedule,  // 定时任务
   };
   ```

3. **换宿主**：只需修改接口名（把 `window.suiseek` 换成新宿主注入的对象），设计规范和模板结构可直接复用。

---

## 设计理念

> [!NOTE]
> **温暖清爽**：默认暖色系设计（暖色背景、暖棕文字、暖橙强调色），每个功能区块是独立卡片，单列居中布局天然适配手机和宽屏。换主题只改 `:root` 的 CSS 变量，其余样式自动跟随。

> [!NOTE]
> **单文件**：一个工作台就是一个独立的 HTML 文件，内联全部样式和脚本，不依赖外链、网络、本地存储或其他文件——便于发布、回滚和在个人空间内隔离读写。

> [!NOTE]
> **审批与安全**：所有用户可见状态走统一的状态提示条；agent 任务、连接器调用、定时任务的新增与变更都必须由用户点击触发并经宿主确认；持久化前先做大小检查，冲突时交用户决定；模板层面用 `textContent` 注入外部文本，避免注入风险。

---

## 许可

MIT，见 [LICENSE](LICENSE)。
