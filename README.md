# Auto Sender — 自动化资料收集与邮件发送

一个结构化的自动化邮件工作流 Skill：收集资料、生成报告、打包文件，并通过 SMTP 发送邮件，支持单发与批量发送。

所有智能体、所有任务共用一个**共享发信库**：一份通讯录、一份长期发信记录，每次发信只是在库里新开一个 session。

## 功能

- **共享发信库**：全机 / 全工作区唯一一份，不在各个工作区里重复建 `auto_sender/`
- **Session 隔离**：每次发信在 `sessions/YYYYMMDDHHMM/` 里完成——材料 + `configs.json` 自包含
- **共享通讯录**：`contacts.json`（+ 可读版 `contacts.md`），发送前先查、发送后自动登记
- **长期发信记录**：每次发送追加一行到 `log.txt`，失败记录原因并继续下一个
- **单发与批量**：支持单个收件人，也支持按邮箱列表批量投递，可为每个收件人生成不同内容
- **凭据安全**：SMTP 凭据只来自环境变量（`SMTP_SERVER`、`SMTP_PORT`、`SMTP_SENDER_EMAIL`、`SMTP_AUTH_CODE`），不写进配置、不入库、不打印
- **多邮箱收发**：`mailboxes.json` 注册表按名字管理多个邮箱（只写主机/地址与环境变量名）；`configs.json` 的 `sender_account` 选发件邮箱，`inbox.py --account` 读收件箱（IMAP，默认只读）
- **富文本正文**：`task.html` / `task.html_file` 写 HTML，以 `multipart/alternative`（纯文本 + HTML）发送；省略 `body` 时自动从 HTML 提取纯文本
- **多种附件**：`attachments` 列表可放任意多个文件（路径字符串或 `{"path", "filename"}`），按扩展名识别 MIME 类型

## 适用场景

| 场景 | 示例 |
|:---|:---|
| 行业调研 | “查找光学行业的发展现状，整理报告发送到我的邮箱” |
| 工作日报 | “帮我写一个工作日报，发到 user@example.com” |
| 文献打包 | “搜索 2026 年 OE 上关于涡旋光的论文，打包发送” |
| 岗位应聘 | “阅读这个招聘链接，整理简历发送应聘” |
| 批量投递 | “把这份简历依次发给这些邮箱” / “每个人的称呼和正文要不同” |

## 文件结构

```
email-home/                      # 共享发信库（全机唯一一份，位置自定）
├── contacts.json / contacts.md  # 通讯录：真源 / 可读版
├── contact_lookup.py            # 查联系人
├── add_contact.py               # 登记 / 更新联系人
├── log.txt                      # 长期发信记录（append-only，每封一行）
├── send_papers.py               # 核心发送脚本
├── mail_accounts.py             # 多邮箱账号注册表助手
├── inbox.py                     # 收件箱（IMAP：list / unread / show / search / mark / move）
└── sessions/
    └── YYYYMMDDHHMM/            # 每次发信一个 session
        ├── configs.json         # 本次 session 的任务配置
        └── ...                  # 本次任务的材料与交付物
```

## 使用方式

1. 首次使用：准备一个共享发信库目录（如 `~/email-home/`，由 `EMAIL_HOME` 环境变量指定），并在环境变量里配置 SMTP 四项；要多个邮箱就再加一份 `mailboxes.json` 注册表。
2. 描述任务，例如“把这份材料发给这个邮箱列表”。
3. Agent 会先查通讯录，在 `sessions/YYYYMMDDHHMM/` 里准备材料与 `configs.json`，然后逐个发送；邮件的记录与新收件人会自动写入共享库。

## 注意事项

- SMTP 凭据只读环境变量，不要写进 `configs.json`，不要提交到版本库。
- 附件路径支持绝对路径，也支持相对 session 文件夹的相对路径。
- 批量发送由 Agent 在对话中编排，支持 TXT / CSV / Excel / Markdown 表格等任意列表格式。

## 在线查看

- 工作流可视化页：https://alice-p197.github.io/auto_sender_docs/

## 仓库内容

- `index.html` — 入口页（跳转到工作流可视化页）
- `SKILL.md` — Skill 定义文档（Agent 执行工作流）
- `auto_sender_workflow.html` — 工作流可视化说明
