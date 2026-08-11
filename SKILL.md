---
name: "auto-sender"
description: "Automated email workflow: collect materials, generate reports, package files, send via SMTP with batch support. Invoke when user asks to search & send, batch email, daily report delivery, job applications, or any task involving email with attachments."
---

# Auto Sender — Automated Material Collection & Email Delivery

## Overview

Auto Sender is a structured, repeatable pipeline for email tasks. Three-phase architecture: one-time SMTP setup → per-task content preparation → email delivery with logging. Supports single and batch sending with differentiated content per recipient.

## Three-Phase Architecture

```
+-------------------+     +-------------------+     +-------------------+
|   首次执行         |     |   每次任务         |     |   邮件发送         |
| (One-time Setup)  | --> | (Per-task Exec)   | --> | (Email Delivery)  |
+-------------------+     +-------------------+     +-------------------+
  - Create dirs/files       - Create folder         - Update configs.json
  - Configure SMTP          - Prepare materials     - Run send_papers.py
                              (web search / files)  - Write log entry
                            - Generate deliverables
```

## Application Scenarios

| Scenario | Trigger Example | Workflow |
|:---|:---|:---|
| **行业调研** | "查找光学行业的发展现状，整理报告发送到我的邮箱" | 网络搜索 → 生成总结 PDF → 发送 |
| **工作日报** | "帮我写一个工作日报，发到user@example.com" | 汇总当日工作 → 生成 PDF → 发送 |
| **文献打包** | "搜索2026年OE上关于涡旋光的论文，打包发送" | 搜索论文 → 下载/整理 → 打包 → 发送 |
| **岗位应聘** | "阅读这个招聘链接，整理简历发送应聘" | 解析JD → 匹配简历 → 撰写邮件 → 发送 |
| **批量投递（相同内容）** | "把这份简历依次发给这些邮箱" | 遍历列表 → 逐个更新 config → 逐个发送 |
| **批量投递（差异化内容）** | "把简历发给这些导师，每个人的称呼和正文要不同" | 遍历列表 → 定制内容 → 更新 config → 逐个发送 |
| **文件分发** | "把这份材料发给这个邮箱列表" | 确认附件 → 批量发送 |

---

## Phase 1: First-Time Setup

When `auto_sender/` does not exist in the workspace:

### Step 1 — Create Directory Structure

```
auto_sender/
├── configs.json          # SMTP + task configuration
├── send_papers.py        # Core email sending script
├── log.txt               # One log line per email sent
├── YYYYMMDDHHMM/         # Timestamped task folder
└── helper_scripts/       # Temporary helper scripts
```

### Step 2 — Collect SMTP Credentials

Ask the user for all four items. Do NOT proceed with missing values.

| Parameter    | Example               | Description               |
|:-------------|:----------------------|:--------------------------|
| SMTP Server  | `smtp.163.com`        | SMTP server address       |
| SMTP Port    | `465`                 | Port (usually 465 for SSL)|
| Sender Email | `sender@163.com`      | Sender email address      |
| Auth Code    | `XXXXXXXXXXXXXXXX`    | SMTP authorization code   |

### Step 3 — Create Core Files

**`configs.json` template:**

```json
{
  "smtp": {
    "server": "<SMTP_SERVER>",
    "port": <SMTP_PORT>,
    "sender_email": "<SENDER_EMAIL>",
    "auth_code": "<AUTH_CODE>"
  },
  "task": {
    "topic": "<TASK_TOPIC>",
    "subject": "<EMAIL_SUBJECT>",
    "body": "<EMAIL_BODY>",
    "receiver_email": "<RECEIVER_EMAIL>",
    "batch_folder": "<YYYYMMDDHHMM>"
  },
  "attachments": [
    {
      "path": "<relative_to_batch_folder_or_absolute>",
      "description": "<human-readable description>"
    }
  ]
}
```

**`send_papers.py`** — See [Appendix A](#appendix-a--send_paperspy).

**`log.txt`** — Empty file for append-only logging.

### SMTP Rules

- Collected **once** and reused across all tasks.
- Never modify `smtp` section after setup.
- On provider change, update only the `smtp` section.

---

## Phase 2: Per-Task Execution

### Task Lifecycle — When to Create a New Folder

| Situation | Action |
|:---|:---|
| User initiates a **brand-new task** (e.g., "搜索涡旋光论文") | Create a new `YYYYMMDDHHMM` folder |
| User does **follow-up work** on the same task (e.g., "把刚才的论文打包发送") | **Reuse** the existing folder |
| User asks to **send to a different recipient** but same materials | **Reuse** the existing folder |
| User starts a **completely unrelated task** (e.g., after finishing papers, starts "整理招聘信息") | Create a new `YYYYMMDDHHMM` folder |

**Rule of thumb**: If the user's request references the current task's materials or results ("刚才的", "这个", "把这些"), reuse the same folder. If the request is a new topic with no reference to prior work, create a new folder.

### Step 1 — Create or Reuse Task Folder

**New task**: Generate `auto_sender/<YYYYMMDDHHMM>/` (e.g., `202608081430`).

**Continuing task**: Use the existing `batch_folder` from `configs.json`. Do NOT create a new folder.

### Step 2 — Ingest User Files

If the user uploads attachments for this task:

1. Copy each uploaded file into the task folder.
2. Record the copied path (relative to the task folder) for later use in `attachments`.

```
User uploads: C:\...\attachments\简历.pdf
       ↓ copy
Task folder:  auto_sender/202608081430/简历.pdf
       ↓ record in attachments
configs.json: {"path": "简历.pdf", "description": "个人简历"}
```

This ensures all task materials are self-contained under one folder. Subsequent operations — generating reports, creating zips, updating attachments — all happen within this same folder.

### Step 3 — Prepare Content

- **Network Search**: Use WebSearch / WebFetch to gather information, download files. Save into the task folder.
- **User-Provided Files**: Already copied into the task folder in Step 2.

### Step 4 — Generate Deliverables

Produce task-specific files in the task folder. Naming is flexible and determined by the task:

| Task Type | Example Deliverables |
|:---|:---|
| 行业调研 | `行业调研报告.pdf`, `数据汇总.xlsx` |
| 工作日报 | `工作日报_20260808.pdf` |
| 文献打包 | `论文列表.txt`, `论文合集.zip` |
| 岗位应聘 | `简历.pdf`, `代表作品.pdf` |

**Compression**: If a zip is needed, create it ad-hoc with `shutil.make_archive` in a helper script — no built-in zip config.

**Helper scripts**: Create in `helper_scripts/` as temporary files. Not part of deliverables.

### Step 5 — Update `configs.json`

Modify the `task` section and `attachments` array. The `smtp` section stays untouched.

```json
"task": {
  "topic": "<new_topic>",
  "subject": "<email_subject>",
  "body": "<email_body>",
  "receiver_email": "<target@example.com>",
  "batch_folder": "<new_timestamp>"
},
"attachments": [
  {
    "path": "<relative_to_batch_folder_or_absolute>",
    "description": "<human-readable description>"
  }
]
```

**Attachment path resolution rules:**

| Path Type | Example | Resolved To |
|:---|:---|:---|
| Absolute | `C:\Users\...\file.pdf` | Used as-is |
| Relative | `report.pdf` | `{configs.json_dir}/{batch_folder}/report.pdf` |

Relative paths are resolved against `{base_dir}/{batch_folder}`, so all task files
naturally live under the timestamped task folder. Absolute paths are still
supported for edge cases (e.g., referencing a file outside the project).

---

## Phase 3: Email Sending

### Single Recipient

```bash
cd auto_sender && python send_papers.py
```

Reads `configs.json`, attaches files, sends, writes one log line.

### Batch Sending

Batch sending is **orchestrated by the AI in conversation**, not by a fixed
script. The AI reads the user's list in whatever format it comes (TXT, CSV,
Excel, Markdown table, inline text), then iterates:

```
for each entry in the list:
    1. AI extracts recipient info from the list
       (email is mandatory; name, affiliation, context are optional)
    2. AI prepares customized content based on user's instructions:
       - subject  → differentiated or same
       - body     → differentiated or same
       - attachments → shared or per-recipient
    3. AI updates configs.json (task + attachments fields)
    4. AI runs: python send_papers.py
    5. log.txt gets one entry automatically
    6. If send fails → log error, continue to next
```

**No fixed list format.** The user's list can be a TXT with `|` separators, a CSV
attached, an Excel file, a Markdown table, or even inline text pasted in chat.
The AI parses it on the fly.

**No fixed content template.** The AI generates each recipient's subject, body,
and attachments based on the user's natural-language instructions. Examples:

| User instruction | AI behavior |
|:---|:---|
| "用同一个模板，把称呼换掉就行" | Same subject/body, replace name only |
| "每个导师的主题要体现研究方向，正文要不同" | Build unique subject from research field, write tailored body |
| "前5个用简历A，后5个用简历B" | Switch attachment path per recipient |
| "发给公司的不要论文附件" | Omit attachments for certain recipients |

**The entire batch counts as one task** — all recipients share the same
`batch_folder` and `topic`. Each recipient gets its own log line.

**Error handling:** Failed sends are skipped. After the batch, report totals.

### Logging

Every `send_papers.py` invocation writes one line to `log.txt`:

```
[YYYY-MM-DD HH:MM:SS] folder=<batch_folder> | <OK/FAIL> | topic=<topic> | From <sender> | to <recipient> | <details>
```

- Each recipient gets its own log line.
- Failed sends include the error reason in `<details>`.

---

## Quality Rules

- Timestamped folders: `YYYYMMDDHHMM` (e.g., `202608081430`).
- `configs.json` updates: only modify `task` and `attachments`; never touch `smtp`.
- Attachment paths: use absolute paths where possible, or relative paths explicitly resolved against `configs.json` directory.
- Code lines must not exceed 100 characters.
- Chinese text in PDFs: SimSun (宋体) at 四号 (14pt).
- English text in PDFs: Times New Roman at 四号 (14pt).
- Reports must not contain "AI Generated" watermarks.
- Each task is isolated by its timestamped folder.

---

## Appendix A — `send_papers.py`

Create as `auto_sender/send_papers.py` during first-time setup. This is the only script needed — no separate batch or zip scripts.

```python
"""
send_papers.py -- Email Sender
==============================
Reads configs.json, resolves attachment paths, sends email, writes log.
Attachment paths: absolute paths are used as-is; relative paths are
resolved against the configs.json directory.

Usage:
    python send_papers.py [config_path]
    config_path: path to configs.json (default: ./configs.json)
"""

import json
import os
import sys
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.mime.base import MIMEBase
from email import encoders
from datetime import datetime


def load_config(config_path):
    """Load configuration from JSON file."""
    if not os.path.exists(config_path):
        print(f"[ERROR] Config file not found: {config_path}")
        sys.exit(1)
    with open(config_path, "r", encoding="utf-8") as f:
        return json.load(f)


def write_log(base_dir, config, success, msg):
    """Append one entry to log.txt."""
    log_path = os.path.join(base_dir, "log.txt")
    task = config["task"]
    smtp = config["smtp"]
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    status = "OK" if success else "FAIL"
    entry = (
        f"[{timestamp}] folder={task['batch_folder']} | {status} | "
        f"topic={task['topic']} | From {smtp['sender_email']} "
        f"| to {task['receiver_email']} | {msg}\n"
    )
    with open(log_path, "a", encoding="utf-8") as f:
        f.write(entry)
    print(f"[LOG] {entry.strip()}")


def resolve_path(base_dir, batch_folder, path):
    """Resolve attachment path.
    Absolute paths are used as-is.
    Relative paths are resolved against {base_dir}/{batch_folder}.
    This ensures all task files naturally live under the task folder.
    """
    if os.path.isabs(path):
        return path
    return os.path.join(base_dir, batch_folder, path)


def attach_file(msg, file_path, filename=None):
    """Attach a single file. Returns True on success."""
    if not os.path.exists(file_path):
        print(f"  WARNING: file not found, skipping: {file_path}")
        return False
    with open(file_path, "rb") as f:
        part = MIMEBase("application", "octet-stream")
        part.set_payload(f.read())
        encoders.encode_base64(part)
        part.add_header(
            "Content-Disposition", "attachment",
            filename=filename or os.path.basename(file_path)
        )
        msg.attach(part)
    size_mb = os.path.getsize(file_path) / (1024.0 * 1024.0)
    print(f"        Attached: {os.path.basename(file_path)} "
          f"({size_mb:.1f} MB)")
    return True


def send_email(config, base_dir):
    """Send one email based on config. Returns (success, message)."""
    smtp_cfg = config["smtp"]
    task = config["task"]
    attachments = config.get("attachments", [])
    batch_folder = task["batch_folder"]

    msg = MIMEMultipart()
    msg["From"] = smtp_cfg["sender_email"]
    msg["To"] = task["receiver_email"]
    msg["Subject"] = task["subject"]
    msg.attach(MIMEText(task["body"], "plain", "utf-8"))

    print(f"[EMAIL] From: {smtp_cfg['sender_email']}")
    print(f"[EMAIL] To: {task['receiver_email']}")
    print(f"[EMAIL] Subject: {task['subject']}")

    attached_count = 0
    total_size = 0
    for item in attachments:
        fpath = resolve_path(base_dir, batch_folder, item["path"])
        if attach_file(msg, fpath):
            attached_count += 1
            total_size += os.path.getsize(fpath)

    try:
        server = smtplib.SMTP_SSL(smtp_cfg["server"], smtp_cfg["port"])
        server.login(smtp_cfg["sender_email"], smtp_cfg["auth_code"])
        server.sendmail(
            smtp_cfg["sender_email"],
            task["receiver_email"],
            msg.as_string()
        )
        server.quit()
        msg_ok = (
            f"Sent ({total_size/(1024.0*1024.0):.1f} MB, "
            f"{attached_count} attachments)"
        )
        print(f"[EMAIL] {msg_ok}")
        return True, msg_ok
    except Exception as e:
        error_msg = f"send failed: {e}"
        print(f"[EMAIL] {error_msg}")
        return False, error_msg


def main():
    config_path = sys.argv[1] if len(sys.argv) > 1 else "configs.json"
    base_dir = os.path.dirname(os.path.abspath(config_path))

    print("=" * 80)
    print(f"  send_papers.py -- Email Sender")
    print(f"  Time: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("=" * 80)

    config = load_config(config_path)
    success, msg = send_email(config, base_dir)
    write_log(base_dir, config, success, msg)

    print("=" * 80)
    if success:
        print("  All done! Email sent successfully.")
    else:
        print("  Email sending failed. Check SMTP config.")
    print("=" * 80)


if __name__ == "__main__":
    main()
```