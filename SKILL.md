---
name: "auto-sender"
description: "Automated email workflow built around one shared email home (one contact book, one long-term send log, one session per task): collect materials, generate reports, package files, send via SMTP with batch support. Invoke when user asks to search & send, batch email, daily report delivery, job applications, or any task involving email with attachments.; supports multiple mailbox accounts (send + IMAP inbox), rich-text HTML bodies, and multiple attachments"
---

# Auto Sender — Shared Email Home

## Overview

Auto Sender is a structured, repeatable pipeline for email tasks built around
**one shared email home** — a single directory used by every agent and every
session on the machine:

- **one contact book** — `contacts.json` (+ human-readable `contacts.md`)
- **one long-term send log** — `log.txt` (append-only, one line per email)
- **one session per task** — `sessions/YYYYMMDDHHMM/` (materials + `configs.json`)
- **multiple mailboxes** — one account registry (`mailboxes.json`); `sender_account` picks the sender, `inbox.py --account` reads an inbox (IMAP, read-only by default)
- **rich-text body** — `task.html` / `task.html_file` sends `multipart/alternative` (plain text + HTML)
- **multiple attachments** — `attachments` accepts any number of files (string paths or `{"path", "filename"}`); MIME type is guessed from the extension

Do **not** create a new `auto_sender/` folder in each workspace. When you need
to send email, open a **new session** under `<email-home>/sessions/` and reuse
the shared contact book and the shared log.

```
email-home/                      # 共享发信库（全机唯一一份，位置自定，如 ~/email-home/）
├── contacts.json                # 通讯录（唯一真源）
├── contacts.md                  # 通讯录可读版（脚本自动生成）
├── contact_lookup.py            # 查联系人
├── add_contact.py               # 登记 / 更新联系人并重建 contacts.md
├── log.txt                      # 长期发信记录（append-only，每封一行）
├── send_papers.py               # 核心发送脚本
├── mail_accounts.py             # 多邮箱账号注册表助手（读 mailboxes.json）
├── inbox.py                     # 收件箱（IMAP：list / unread / show / search / mark / move）
├── AGENTS.md (optional)         # 发信规则 / 用户资料，供 Agent 阅读
└── sessions/
    └── YYYYMMDDHHMM/            # 每次发信一个 session：材料 + configs.json
```

## Workflow at a Glance

```
Phase 1 (once)             Phase 2 (per task)                 Phase 3 (send)
共享发信库已就绪      →     在 sessions/ 下新建或复用      →   查通讯录 → 读 configs.json
                            准备材料、交付物                     → SMTP 发送 → 追加 log.txt
                            写 session 的 configs.json           → 新收件人自动登记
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

## Phase 1: One-Time Setup (Shared Email Home)

Run only when the shared email home does not exist yet. Create it **once**;
every later task and every agent reuses it.

### Step 1 — Choose the Email Home

Pick a fixed, permanent directory — e.g. `~/email-home/` or a shared folder
your agents already read — and expose its path as the environment variable
`EMAIL_HOME` (the scripts also accept explicit paths). Never keep a second
copy per workspace.

### Step 2 — Create the Directory Structure

```
email-home/
├── contacts.json          # {"updated": "YYYY-MM-DD", "contacts": []}
├── contacts.md            # generated from contacts.json
├── contact_lookup.py      # lookup script   (Appendix B)
├── add_contact.py         # add/update script (Appendix C)
├── log.txt                # empty, append-only
├── send_papers.py         # core sender     (Appendix A)
└── sessions/              # one folder per send task, created on demand
```

### Step 3 — SMTP Credentials (Environment Variables Only)

| Variable | Example | Description |
|:---|:---|:---|
| `SMTP_SERVER` | `smtp.example.com` | SMTP server address |
| `SMTP_PORT` | `465` | Port (usually 465 for SSL) |
| `SMTP_SENDER_EMAIL` | `sender@example.com` | Sender email address |
| `SMTP_AUTH_CODE` | `<app-password>` | SMTP authorization code |

- `send_papers.py` reads these environment variables **first**; it only falls
  back to a `smtp` block inside `configs.json` when the variables are missing.
- **Never** write the auth code into `configs.json`, logs, session files or
  version control. Never print it.
- On provider change, update only the environment variables.

---

### Step 4 — Multiple Mailboxes (optional, registry-based)

A single machine can use several mailboxes for both sending and receiving. Accounts
live in one registry file `mailboxes.json` (kept **outside** version control, in the
secrets directory). It stores only host/port/address and the **names** of the
environment variables that hold the user and the auth code — never the secrets.

```json
{
  "default": "work",
  "accounts": {
    "work":   {"address": "me@example.com",  "smtp_host": "smtp.example.com", "smtp_port": 465,
               "imap_host": "imap.example.com", "imap_port": 993,
               "user_env": "WORK_EMAIL_USER", "pass_env": "WORK_EMAIL_CODE"},
    "backup": {"address": "me@backup.example", "smtp_host": "smtp.backup.example", "smtp_port": 465,
               "imap_host": "imap.backup.example", "imap_port": 993,
               "user_env": "BACKUP_EMAIL_USER", "pass_env": "BACKUP_EMAIL_CODE"}
  }
}
```

- `mail_accounts.py` reads this registry: `resolve(name, "smtp"|"imap")` returns
  host/port/user/password/address; credentials come from the env vars named in the entry.
- **Sending**: put `"sender_account": "<name>"` at the top level of `configs.json`.
  Omit it to keep the legacy single-mailbox behaviour (`SMTP_*` env vars).
- **Receiving**: `python inbox.py list --account <name>` (see Phase 4).
- Adding a mailbox = add one registry entry and export its two environment variables.

---

## The Shared Contact Book

1. **Look up before sending:**
   `python contact_lookup.py <name|alias|email>` — or `--list` to print all.
2. **Not found** → treat as a new contact. After a successful send,
   `send_papers.py` registers the recipient automatically. To add or enrich
   manually:
   `python add_contact.py <email> [name] --org ORG --role ROLE --alias A --note NOTE`
3. **Existing email** → enrich empty fields or append aliases / notes; never
   create duplicates.
4. `contacts.md` is regenerated from `contacts.json` on every change — always
   edit through the scripts, never by hand.

---

## Phase 2: Per-Task Execution (Sessions)

### Session Lifecycle — When to Create a New Session

| Situation | Action |
|:---|:---|
| User initiates a **brand-new task** (e.g., "搜索涡旋光论文") | Create a new `sessions/YYYYMMDDHHMM/` |
| User does **follow-up work** on the same task (e.g., "把刚才的论文打包发送") | **Reuse** the existing session |
| User asks to **send to a different recipient** but same materials | **Reuse** the existing session |
| User starts a **completely unrelated task** (e.g., after finishing papers, starts "整理招聘信息") | Create a new `sessions/YYYYMMDDHHMM/` |

**Rule of thumb**: If the user's request references the current task's
materials or results ("刚才的", "这个", "把这些"), reuse the same session.
If the request is a new topic with no reference to prior work, create a new
session inside `sessions/`.

### Step 1 — Create or Reuse the Session Folder

**New task**: create `<email-home>/sessions/<YYYYMMDDHHMM>/` (e.g.
`202608081430`).

**Continuing task**: reuse the `batch_folder` from the session's `configs.json`.
Do NOT create a new folder.

### Step 2 — Ingest User Files

If the user uploads attachments for this task:

1. Copy each uploaded file into the session folder.
2. Record the copied path (relative to the session folder) in `attachments`.

```
User uploads: /path/to/uploads/简历.pdf
       ↓ copy
Session folder:  sessions/202608081430/简历.pdf
       ↓ record in attachments
configs.json:    {"path": "简历.pdf", "description": "个人简历"}
```

All task materials stay self-contained under one session folder.

### Step 3 — Prepare Content

- **Network Search**: Use WebSearch / WebFetch to gather information, download
  files. Save into the session folder.
- **User-Provided Files**: Already copied into the session folder in Step 2.

### Step 4 — Generate Deliverables

Produce task-specific files in the session folder:

| Task Type | Example Deliverables |
|:---|:---|
| 行业调研 | `行业调研报告.pdf`, `数据汇总.xlsx` |
| 工作日报 | `工作日报_20260808.pdf` |
| 文献打包 | `论文列表.txt`, `论文合集.zip` |
| 岗位应聘 | `简历.pdf`, `代表作品.pdf` |

**Compression**: If a zip is needed, create it ad-hoc with `shutil.make_archive`
in a helper script inside the session folder.

### Step 5 — Write `sessions/<id>/configs.json`

```json
{
  "sender_account": "<account-name-from-mailboxes.json; optional>",
  "smtp": {},
  "task": {
    "topic": "<TASK_TOPIC>",
    "subject": "<EMAIL_SUBJECT>",
    "body": "<PLAIN_TEXT_BODY (optional when html is given)>",
    "html": "<optional: HTML body string>",
    "html_file": "<optional: path to an HTML file (relative to session folder or absolute)>",
    "receiver_email": "<RECEIVER_EMAIL>",
    "batch_folder": "<YYYYMMDDHHMM>"
  },
  "attachments": [
    "report.pdf",
    {"path": "figures/fig1.png", "filename": "Figure-1.png"},
    {"path": "<relative_to_session_folder_or_absolute>", "description": "<human-readable description>"}
  ]
}
```

- `sender_account` — optional; picks a mailbox from `mailboxes.json`. Omit it to use the
  legacy `SMTP_*` env variables (single mailbox).
- `task.body` — plain-text body. With `html` / `html_file` the mail is sent as
  `multipart/alternative` (plain text + HTML). If `body` is omitted, plain text is derived
  from the HTML automatically.
- `attachments` — any number of files. Each item is either a path string or an object with
  `path` (+ optional `filename` / `description`). MIME type is guessed from the extension
  (`pdf`, images, `json`, `csv`, `zip`, text, …).
- `"smtp": {}` — credentials come from the environment variables (Phase 1).
- `batch_folder` must equal the session folder name.
- Only `task` and `attachments` change between recipients in batch mode.

**Attachment path resolution rules:**

| Path Type | Example | Resolved To |
|:---|:---|:---|
| Absolute | `/path/to/file.pdf` | Used as-is |
| Relative | `report.pdf` | `<session folder>/report.pdf` |

Relative paths are resolved against the folder that holds `configs.json`
(the session folder), so all task files naturally live inside the session.

---

## Phase 3: Email Sending

### Single Recipient

```bash
python <email-home>/send_papers.py <email-home>/sessions/YYYYMMDDHHMM/configs.json
```

Reads the session config, resolves attachments, sends via SMTP SSL, appends
one line to the shared `log.txt`, and registers an unknown recipient in
`contacts.json`.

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
    3. AI updates the session's configs.json (task + attachments fields)
    4. AI runs: python <email-home>/send_papers.py <email-home>/sessions/<id>/configs.json
    5. log.txt gets one entry automatically
    6. If send fails → log error, continue to next
```

**No fixed list format.** TXT with `|` separators, CSV, Excel, a Markdown
table, or inline text pasted in chat — the AI parses it on the fly.

**No fixed content template.** The AI generates each recipient's subject,
body and attachments from the user's natural-language instructions:

| User instruction | AI behavior |
|:---|:---|
| "用同一个模板，把称呼换掉就行" | Same subject/body, replace name only |
| "每个导师的主题要体现研究方向，正文要不同" | Build unique subject from research field, write tailored body |
| "前5个用简历A，后5个用简历B" | Switch attachment path per recipient |
| "发给公司的不要论文附件" | Omit attachments for certain recipients |

**The entire batch counts as one session** — all recipients share the same
`batch_folder` and `topic`. Each recipient gets its own log line.

**Error handling:** Failed sends are skipped. After the batch, report totals.

### Logging

Every `send_papers.py` invocation appends one line to the shared
`<email-home>/log.txt`:

```
[YYYY-MM-DD HH:MM:SS] folder=<batch_folder> | <OK/FAIL> | topic=<topic> | From <sender> | to <recipient> | <details>
```

- Each recipient gets its own log line.
- Failed sends include the error reason in `<details>`.
- The log is shared and long-term: never clear it, never keep a second copy
  per session.

---

## Phase 4 — Reading the Inbox (IMAP, `inbox.py`)

`inbox.py` lives beside `send_papers.py`. It uses the same `mailboxes.json` registry
(`imap_host` / `imap_port` per account) and the account's `user_env` / `pass_env`.

```bash
python inbox.py list      --account work --days 7 --limit 15   # recent mail (● = unread)
python inbox.py list      --account work --unread              # unread only
python inbox.py unread    --account work                       # unread count
python inbox.py show      <uid> --account work                 # read body (text; HTML stripped)
python inbox.py search    <keyword> --account work             # subject/from in latest 200
python inbox.py mailboxes --account work                       # list folders
python inbox.py mark      <uid> --read --account work          # only on explicit request
python inbox.py move      <uid> <folder> --account work        # only on explicit request
```

- **Read-only by default** — `list / unread / show / search / mailboxes` never change anything.
- `mark` / `move` are only used when the user explicitly asks; deleting means moving to Trash.
- Auth codes are never printed; mail bodies are used for the current task only.

---

## Quality Rules

- Sessions live in `<email-home>/sessions/YYYYMMDDHHMM/` (e.g., `202608081430`).
- One contact book (`contacts.json`), one log (`log.txt`) — shared by all
  agents and all sessions. Never copy them into a workspace.
- Never write SMTP credentials into `configs.json`, logs, outputs or git.
- Attachment paths: absolute paths as-is, or relative paths resolved against
  the session folder that holds `configs.json`.
- Code lines must not exceed 100 characters.
- Chinese text in PDFs: SimSun (宋体) at 四号 (14pt).
- English text in PDFs: Times New Roman at 四号 (14pt).
- Reports must not contain "AI Generated" watermarks.
- Each task is isolated by its session folder.

---

## Appendix A — `send_papers.py`

Place in the root of the shared email home (together with `mail_accounts.py` and `inbox.py`).

```python
"""
send_papers.py -- Email Sender（共享发信库版）
================================================
Reads one session's configs.json (sessions\\<YYYYMMDDHHMM>\\configs.json),
resolves attachments, sends the email via SMTP, appends one line to the
shared send log, and auto-registers unknown recipients in the contact book.

Shared store (single source of truth on this machine):
    <email-home>/
        contacts.json / contacts.md / add_contact.py / contact_lookup.py
        log.txt                          # 发信记录（append-only）
        sessions\\<YYYYMMDDHHMM>\\        # 每次发信的 session（材料 + configs.json）

Attachment paths: absolute paths are used as-is; relative paths are
resolved against the directory that holds configs.json (the session folder).
SMTP credentials: config["sender_account"] picks a mailbox from
dev\\secrets\\mailboxes.json (default 163); without it, env vars SMTP_* win
over the config's smtp block.
Body: task["body"] plain text, and/or task["html"] / task["html_file"] for rich text
(multipart/alternative). Attachments: list of path strings or {"path","filename"}.

Usage:
    python send_papers.py sessions/<YYYYMMDDHHMM>/configs.json

Exit codes:
    0 -- email sent successfully
    1 -- configuration error or send failure (still logged)
"""

import json
import mimetypes
import os
import re
import sys
import smtplib
from datetime import datetime
from email import encoders
from email.mime.base import MIMEBase
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText

DEFAULT_SHARED_DIR = os.path.join(os.path.expanduser("~"), "email-home")


def shared_dir():
    """Shared email store: env override -> fixed path -> this script's directory."""
    d = os.environ.get("EMAIL_SHARED_DIR") or DEFAULT_SHARED_DIR
    if os.path.isdir(d):
        return d
    return os.path.dirname(os.path.abspath(__file__))


def load_config(config_path):
    """Load configuration from JSON file."""
    if not os.path.exists(config_path):
        print(f"[ERROR] Config file not found: {config_path}")
        sys.exit(1)
    with open(config_path, "r", encoding="utf-8") as f:
        return json.load(f)


def _mail_accounts():
    d = shared_dir()
    if d not in sys.path:
        sys.path.insert(0, d)
    import mail_accounts
    return mail_accounts


def resolve_smtp(config):
    """SMTP settings.

    config["sender_account"] names a mailbox in dev\\secrets\\mailboxes.json (163 / qq / ...).
    Without it, legacy behaviour: SMTP_* env vars win over the config's smtp block.
    """
    acct = str(config.get("sender_account") or config.get("account") or "").strip().lower()
    if acct:
        try:
            a = _mail_accounts().resolve(acct, "smtp")
        except KeyError as e:
            print("[ERROR]", e)
            sys.exit(1)
        if not (a["user"] and a["password"]):
            print(f"[ERROR] mailbox {acct}: missing credentials env (run dev\\secrets\\set-env.ps1)")
            sys.exit(1)
        return {"server": a["host"], "port": a["port"],
                "sender_email": a["user"], "auth_code": a["password"]}
    cfg = config.get("smtp") or {}
    return {
        "server": os.environ.get("SMTP_SERVER") or cfg.get("server", ""),
        "port": int(os.environ.get("SMTP_PORT") or cfg.get("port") or 465),
        "sender_email": os.environ.get("SMTP_SENDER_EMAIL") or cfg.get("sender_email", ""),
        "auth_code": os.environ.get("SMTP_AUTH_CODE") or cfg.get("auth_code", ""),
    }


def write_log(config, success, msg):
    """Append one entry to the shared log.txt."""
    log_path = os.path.join(shared_dir(), "log.txt")
    task = config["task"]
    smtp = resolve_smtp(config)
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


def resolve_path(base_dir, path):
    """Absolute paths are used as-is; relative paths resolve against base_dir
    (the session folder that holds configs.json)."""
    if os.path.isabs(path):
        return path
    return os.path.join(base_dir, path)


def attach_file(msg, file_path, filename=None):
    """Attach a single file (MIME type guessed from the extension). Returns True on success."""
    if not os.path.exists(file_path):
        print(f"  WARNING: file not found, skipping: {file_path}")
        return False
    name = filename or os.path.basename(file_path)
    ctype, _ = mimetypes.guess_type(name)
    maintype, subtype = ctype.split("/", 1) if ctype and "/" in ctype else ("application", "octet-stream")
    with open(file_path, "rb") as f:
        part = MIMEBase(maintype, subtype)
        part.set_payload(f.read())
        encoders.encode_base64(part)
        part.add_header("Content-Disposition", "attachment", filename=name)
        msg.attach(part)
    size_mb = os.path.getsize(file_path) / (1024.0 * 1024.0)
    print(f"        Attached: {name} ({size_mb:.1f} MB, {maintype}/{subtype})")
    return True


def _load_html(task, base_dir):
    html = task.get("html")
    hf = task.get("html_file")
    if html:
        return html
    if hf:
        p = hf if os.path.isabs(hf) else os.path.join(base_dir, hf)
        if os.path.isfile(p):
            with open(p, encoding="utf-8", errors="replace") as f:
                return f.read()
        print(f"  WARNING: html_file not found: {p}")
    return None


def _html_to_text(html):
    s = re.sub(r"<(style|script)\b[\s\S]*?</\1>", " ", html, flags=re.I)
    s = re.sub(r"<[^>]+>", " ", s)
    return re.sub(r"\s+", " ", s).strip()


def send_email(config, base_dir):
    """Send one email based on config. Returns (success, message)."""
    smtp_cfg = resolve_smtp(config)
    task = config["task"]
    attachments = config.get("attachments", []) or []
    plain = task.get("body", "") or ""
    html = _load_html(task, base_dir)

    msg = MIMEMultipart()
    msg["From"] = smtp_cfg["sender_email"]
    msg["To"] = task["receiver_email"]
    msg["Subject"] = task["subject"]
    if html:
        if not plain:
            plain = _html_to_text(html)
        alt = MIMEMultipart("alternative")
        alt.attach(MIMEText(plain, "plain", "utf-8"))
        alt.attach(MIMEText(html, "html", "utf-8"))
        msg.attach(alt)
    else:
        msg.attach(MIMEText(plain, "plain", "utf-8"))

    print(f"[EMAIL] From: {smtp_cfg['sender_email']}")
    print(f"[EMAIL] To: {task['receiver_email']}")
    print(f"[EMAIL] Subject: {task['subject']}" + ("  (HTML body)" if html else ""))

    attached_count = 0
    total_size = 0
    for item in attachments:
        if isinstance(item, str):
            fpath, fname = resolve_path(base_dir, item), None
        else:
            fpath = resolve_path(base_dir, item["path"])
            fname = item.get("filename") or item.get("name")
        if attach_file(msg, fpath, fname):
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
            f"Sent ({total_size / (1024.0 * 1024.0):.1f} MB, "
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
    print("  send_papers.py -- Email Sender")
    print(f"  Time: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("=" * 80)

    config = load_config(config_path)
    success, msg = send_email(config, base_dir)
    write_log(config, success, msg)

    # Auto-add unknown recipient to the shared contact book after a successful send
    if success:
        try:
            sd = shared_dir()
            if sd not in sys.path:
                sys.path.insert(0, sd)
            from add_contact import add_or_update
            rcpt = config['task']['receiver_email'].strip().lower()
            topic = config['task'].get('topic', '')
            created, c = add_or_update(rcpt, name='', org='', role='auto-added contact',
                                       note=f"auto-added from sent mail ({datetime.now().strftime('%Y-%m-%d')}): {topic}")
            print(f"[CONTACTS] {'Added' if created else 'Existing'} contact: {rcpt}")
        except Exception as e:
            print(f"[CONTACTS] WARN: could not update contact book: {e}")

    print("=" * 80)
    if success:
        print("  All done! Email sent successfully.")
    else:
        print("  Email sending failed. Check SMTP env vars / config / log.txt.")
    print("=" * 80)

    sys.exit(0 if success else 1)


if __name__ == "__main__":
    main()
```

## Appendix B — `contact_lookup.py`

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""Lookup a person/organization/alias in contacts.json.

Usage:
    python contact_lookup.py <name/alias/email>
    python contact_lookup.py --list
"""
import json, os, sys

HERE = os.path.dirname(os.path.abspath(__file__))
DATA = os.path.join(HERE, 'contacts.json')


def load():
    with open(DATA, 'r', encoding='utf-8') as f:
        return json.load(f)['contacts']


def search(query):
    q = query.lower().strip()
    hits = []
    for c in load():
        fields = [c.get('name', ''), c.get('org', ''), c.get('email', ''), c.get('note', '')] + c.get('aliases', [])
        if any(q in str(x).lower() for x in fields if x):
            hits.append(c)
    return hits


def main():
    if len(sys.argv) < 2 or sys.argv[1] in ('-h', '--help'):
        print(__doc__); return
    if sys.argv[1] == '--list':
        for c in load():
            print(f"{c['email']}\t{c.get('name', '')}\t{c.get('org', '')}\t{c.get('role', '')}")
        return
    q = ' '.join(sys.argv[1:])
    hits = search(q)
    if not hits:
        print('NO MATCH for', repr(q)); return
    for c in hits:
        print(f"{c.get('name', '') or '(no name)'} <{c['email']}> | {c.get('org', '')} | {c.get('role', '')}")
        if c.get('aliases'): print('  aliases:', ', '.join(c['aliases']))
        if c.get('note'): print('  note:', c['note'])


if __name__ == '__main__':
    main()
```

---

## Appendix C — `add_contact.py`

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""Add or update a contact in contacts.json and rebuild contacts.md.

Usage:
    python add_contact.py <email> [name] [--org ORG] [--role ROLE] [--alias A] [--note NOTE]
"""
import json, os, sys, argparse, datetime

HERE = os.path.dirname(os.path.abspath(__file__))
DATA = os.path.join(HERE, 'contacts.json')
MD = os.path.join(HERE, 'contacts.md')


def rebuild_md(data):
    lines = ['# Contacts', '', f"Updated: {data.get('updated', '')}", '',
             '| Name | Email | Org / Role | Aliases / Note |', '|---|---|---|---|']
    for c in data['contacts']:
        org = ' / '.join([x for x in [c.get('org', ''), c.get('role', '')] if x])
        al = ', '.join(c.get('aliases', []))
        note = (al + (' — ' if al and c.get('note') else '') + c.get('note', '')).strip()
        lines.append(f"| {c.get('name', '')} | {c['email']} | {org} | {note} |")
    with open(MD, 'w', encoding='utf-8') as f:
        f.write('\n'.join(lines) + '\n')


def add_or_update(email, name='', org='', role='', aliases=None, note=''):
    email = email.strip().lower()
    if not email or '@' not in email:
        raise ValueError('invalid email: ' + repr(email))
    if os.path.exists(DATA):
        data = json.load(open(DATA, encoding='utf-8'))
    else:
        data = {'updated': datetime.date.today().isoformat(), 'contacts': []}
    data['updated'] = datetime.date.today().isoformat()
    aliases = [a for a in (aliases or []) if a]
    existing = None
    for c in data['contacts']:
        if c['email'].lower() == email:
            existing = c
            break
    if existing is None:
        data['contacts'].append({
            'email': email,
            'name': name,
            'org': org,
            'role': role or 'auto-added contact',
            'aliases': sorted(set(aliases + ([name] if name else []))),
            'note': note,
        })
        created = True
    else:
        created = False
        if name and not existing.get('name'): existing['name'] = name
        if org and not existing.get('org'): existing['org'] = org
        if role and not existing.get('role'): existing['role'] = role
        alset = set(existing.get('aliases', []))
        if name: alset.add(name)
        alset.update(aliases)
        existing['aliases'] = sorted(a for a in alset if a and a != email)
        if note and note not in existing.get('note', ''):
            existing['note'] = (existing.get('note', '') + '; ' + note).strip('; ')
    with open(DATA, 'w', encoding='utf-8') as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    rebuild_md(data)
    return created, existing or data['contacts'][-1]


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('email')
    ap.add_argument('name', nargs='?', default='')
    ap.add_argument('--org', default='')
    ap.add_argument('--role', default='')
    ap.add_argument('--alias', action='append', default=[])
    ap.add_argument('--note', default='')
    a = ap.parse_args()
    created, c = add_or_update(a.email, a.name, a.org, a.role, a.alias, a.note)
    print(('ADDED' if created else 'UPDATED'), c['email'], '|', c.get('name', ''), '|', c.get('role', ''))


if __name__ == '__main__':
    main()
```


## Appendix D — `mail_accounts.py`

Multi-mailbox registry helper used by `send_papers.py`, `inbox.py` and notify scripts. Place beside `send_papers.py`; the registry path is `MAIL_REGISTRY` (env) or `mailboxes.json` in the same directory.

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""多邮箱账号注册表。

账号配置在 mailboxes.json（MAIL_REGISTRY 环境变量指定，或与 mail_accounts.py 同目录；只写环境变量名，不写密码 / 授权码）：
{
  "default": "163",
  "accounts": {
    "163": {"address": "...", "smtp_host": "smtp.163.com", "smtp_port": 465,
            "imap_host": "imap.163.com", "imap_port": 993,
            "user_env": "SMTP_SENDER_EMAIL", "pass_env": "SMTP_AUTH_CODE"},
    "qq":  {...}
  }
}
新增邮箱：在 mailboxes.json 加一条，把账号与授权码写进 dev\\secrets 的 env 文件，跑 set-env.ps1。

python mail_accounts.py            # 列出已配置的邮箱（只显示地址与主机，不显示授权码）
"""
import json
import os
import sys

REGISTRY = os.environ.get("MAIL_REGISTRY") or os.path.join(os.path.dirname(os.path.abspath(__file__)), "mailboxes.json")
SECRETS = os.path.dirname(REGISTRY)

_LEGACY = {
    "163": {"address": "", "smtp_host": "smtp.163.com", "smtp_port": 465,
            "imap_host": "imap.163.com", "imap_port": 993,
            "user_env": "SMTP_SENDER_EMAIL", "pass_env": "SMTP_AUTH_CODE"},
    "qq": {"address": "me@qq.example", "smtp_host": "smtp.qq.com", "smtp_port": 465,
           "imap_host": "imap.qq.com", "imap_port": 993,
           "user_env": "QQ_EMAIL_ACCOUNT", "pass_env": "QQ_EMAIL_AUTH_CODE"},
}


def load():
    try:
        with open(REGISTRY, encoding="utf-8") as f:
            d = json.load(f)
        if isinstance(d, dict) and d.get("accounts"):
            return d
    except OSError:
        pass
    return {"default": "163", "accounts": dict(_LEGACY)}


def names():
    return list(load().get("accounts", {}).keys())


def resolve(name=None, kind="smtp"):
    """Return {name, host, port, user, password, address} for an account.

    kind: "smtp" or "imap". Credentials are read from the env vars named in the
    registry (never stored in the registry itself).
    """
    reg = load()
    accts = reg.get("accounts", {})
    name = str(name or reg.get("default") or "163").strip().lower()
    if name not in accts:
        raise KeyError(f"unknown mailbox account: {name} (known: {', '.join(accts)})")
    e = accts[name]
    user = os.environ.get(e.get("user_env", ""), "") or e.get("address", "")
    pwd = os.environ.get(e.get("pass_env", ""), "")
    if not pwd and name == "163":
        try:
            with open(os.path.join(SECRETS, "smtp.json"), encoding="utf-8") as f:
                d = json.load(f)
            s = d.get("smtp", d)
            user = user or s.get("sender_email", "")
            pwd = pwd or s.get("auth_code", "")
        except OSError:
            pass
    if kind == "smtp":
        host, port = e.get("smtp_host", ""), int(e.get("smtp_port", 465))
    else:
        host, port = e.get("imap_host", ""), int(e.get("imap_port", 993))
    return {"name": name, "host": host, "port": port, "user": user,
            "password": pwd, "address": e.get("address", "") or user}


if __name__ == "__main__":
    for n in names():
        a = resolve(n)
        ok = "ok" if (a["user"] and a["password"]) else "MISSING CREDENTIALS"
        print(f"{n:6} {a['address']:26} smtp={a['host']}:{a['port']} imap={resolve(n,'imap')['host']}:{resolve(n,'imap')['port']}  [{ok}]")
```
