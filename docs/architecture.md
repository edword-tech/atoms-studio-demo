# 架构说明

## 定位与边界

Atoms Studio 是一个无需构建步骤的单页静态应用。用户在浏览器中输入需求，选择本地模板或兼容 Chat Completions 的模型生成单文件 HTML，再在隔离的 iframe 中预览、迭代和导出。当前实现没有应用服务端、云数据库或真实多智能体编排；界面中的团队角色和步骤是流程展示。

## 系统架构图

```mermaid
flowchart LR
    U[用户] --> UI[工作台界面<br/>项目、对话、预览与设置]
    UI --> ORCH[生成流程<br/>run / generate]
    ORCH -->|默认模式| T[本地规则与模板<br/>习惯、任务、收支、通用待办]
    ORCH -->|模型模式：HTTPS| API[兼容 Chat Completions 的模型服务]
    T --> HTML[单文件 HTML]
    API -->|返回 HTML| HTML
    HTML --> V[项目版本与当前代码]
    V --> IFRAME[沙箱 iframe 预览]
    V --> CODE[代码查看与 HTML 导出]
    UI <--> STORE[(浏览器 localStorage<br/>项目、对话、版本、模型设置)]
    V --> STORE
```

图中的模型服务由用户自行配置，不是本项目提供的后端。浏览器直接向服务商发送请求，因此服务商必须支持浏览器跨域请求。

## 核心流程

```mermaid
sequenceDiagram
    actor User as 用户
    participant UI as 工作台
    participant Gen as 生成流程
    participant Model as 模板 / 模型服务
    participant Store as localStorage
    participant Preview as iframe
    User->>UI: 输入需求或修改指令
    UI->>Store: 保存项目与对话
    UI->>Gen: 提交需求与当前 HTML（若有）
    Gen->>Model: 选择本地模板，或调用模型接口
    Model-->>Gen: 返回完整 HTML
    Gen->>Store: 保存代码、对话与版本
    Gen->>Preview: 通过 srcdoc 加载 HTML
    User->>UI: 查看代码、切换版本或导出 HTML
```

模型模式每次发送系统指令及用户需求；迭代时附带当前 HTML。返回内容去除可能的 Markdown 代码围栏，并检查是否包含 HTML 文档标签；失败时在对话中展示错误。本地模式通过关键词选择模板和主题色，不能理解任意修改指令。

## 代码结构

| 文件 | 职责 |
| --- | --- |
| `dist/index.html` | 工作台结构、设置对话框和沙箱预览容器 |
| `dist/style.css` | 界面样式及响应式布局 |
| `dist/app.js` | 项目状态、持久化、模板生成、模型请求、预览和导出 |
| `.openai/hosting.json` | Sites 部署配置；静态资源目录为 `dist` |

## 数据与安全边界

- 项目、消息、版本及当前 HTML 存储在浏览器 localStorage 的 `atoms-studio-projects-v1`；模型设置（包括 API Key）保存在 `atoms-studio-settings-v1`。数据仅属于当前浏览器及站点来源，清除站点数据可能导致丢失，也不会跨设备同步。
- API Key 由浏览器直接发送给用户配置的模型服务，localStorage 并非安全密钥库；应仅在可信设备上使用受限密钥。不要把密钥写进源码或提交仓库。
- 预览通过 `sandbox="allow-scripts allow-forms allow-modals"` 的 iframe 加载，不授予 `allow-same-origin`。生成代码可执行脚本，但无法直接读取工作台同源存储。沙箱不等于完整的网络隔离，生成代码仍可能发起网络请求。
- 沙箱中的生成应用可能无法使用 localStorage，因此刷新预览后其内部数据可能丢失。导出的模板 HTML 在普通浏览器页面中尝试使用本地存储；项目版本的持久化与生成应用自身的数据持久化是两回事。
- 版本保存的是完整 HTML 快照；切换历史版本会更新当前代码，但不会创建新版本。导出下载的是当前代码。

## 设计取舍与演进

静态前端降低了部署和体验门槛，也带来浏览器存储容量、单设备数据、客户端密钥和模型 CORS 约束。优先演进方向：

1. 引入服务端代理、密钥管理与模型调用限额，避免长期在浏览器存放密钥。
2. 引入数据库和对象存储，支持项目同步、备份与多设备访问。
3. 加强生成代码隔离、网络策略和自动验证，并为生成应用提供可靠的持久化能力。
4. 将产品规划、代码生成与验证拆成可观测的真实任务，支持失败重试、版本差异和部署流程。
