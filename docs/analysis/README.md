# dingtalk-agent 项目分析

本目录是对 `dingtalk-agent` 仓库的功能与实现原理分析，面向希望理解或二次开发的读者。

## 文档索引

- [01-功能分析.md](01-功能分析.md)：项目定位、功能清单、用户使用方式与数据边界。
- [02-实现原理.md](02-实现原理.md)：整体架构、核心数据流、各模块关键实现与安全设计。

## 一句话概括

`dingtalk-agent` 是一个纯 Go 编写的本地工具：在本机读取并解密钉钉桌面版（V2/V3）的 SQLite 数据库，把加密库转成只读快照，再通过内嵌网页、REST API 和 MCP 暴露聊天记录、日程、工作日志与公告，并借助可选的 OpenAI 兼容模型生成日报、周报与待办事项。

## 代码结构速览

| 路径 | 职责 |
|---|---|
| `main.go` | 入口：命令行子命令、桌面模式、HTTP 服务生命周期、优雅退出与升级重启 |
| `internal/config` | 配置加载与持久化、钉钉账号发现、UID 识别、数据迁移跟随 |
| `internal/decrypt` | V2/V3 密钥派生、按页 AES-ECB 解密、WAL 解密与校验和重算、快照构建 |
| `internal/syncer` | 同步调度、指纹跳过、跨进程锁、状态持久化 |
| `internal/store` | 快照加载与原子切换、SQLite 查询层、消息解析、日历/未读/日志/公告 |
| `internal/analysis` | 日报统计、消息摘要（预算裁剪）、日程、日志与公告格式化 |
| `internal/agentdb` | `agent.db`：总结、待办/待跟踪、AI 对话记录 |
| `internal/ai` | OpenAI 兼容客户端、日报/周报生成、定时调度与重试 |
| `internal/chat` | 内置 AI 对话：工具调用循环、@ 上下文、图片处理 |
| `internal/mcp` | MCP Server（stdio / streamable HTTP）：15 个工具 + 2 个提示词 |
| `internal/web` | HTTP 路由、REST API、静态资源内嵌、访问守卫、前端 SPA |
| `internal/notify` | 新消息规则匹配与系统通知、待办到期提醒 |
| `internal/export` | 会话 JSON 导出（含附件/图片）与 zip 下载 |
| `internal/desktop` | Windows WebView2 / macOS WKWebView 窗口、托盘/菜单栏、原生通知 |
| `internal/update` | GitHub Release 检查、校验、替换、重启与 macOS `.app` 整体替换 |
| `internal/sqlitex` | `modernc.org/sqlite` 连接封装与值类型转换 |
