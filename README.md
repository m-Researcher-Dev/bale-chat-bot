<div align="center">

<img src="assets/gapgpt-banner.svg" alt="bale-chat-bot project banner" width="100%">

</div>

<div align="center">

# 🤖 GapGPT Multi-Chat

**A multi-thread AI chatbot for the Bale platform, powered by OpenAI-compatible models through GapGPT.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Balethon](https://img.shields.io/badge/Platform-Bale-0F9D58?style=for-the-badge)](https://github.com/)
[![SQLite](https://img.shields.io/badge/Storage-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)
[![AI](https://img.shields.io/badge/AI-GapGPT%20%2F%20OpenAI--compatible-412991?style=for-the-badge&logo=openai&logoColor=white)](https://platform.openai.com/)

</div>

---

## 🇬🇧 Overview

GapGPT Multi-Chat is a Bale chatbot that gives each user multiple independent conversation threads. Each thread keeps its own message history, while the bot manages free usage limits and provides administrative tools.

### Features

- Up to five independent conversation threads per user (configurable).
- Separate conversation history for each thread.
- Configurable free-message quota.
- Admin tools for user statistics, broadcasts, and ban management.
- SQLite persistence with WAL support and a custom database layer.
- AI responses through an OpenAI-compatible API endpoint.
- User-facing menus and thread navigation.

### Architecture

| Component | Implementation |
|---|---|
| Bot framework | Balethon |
| Runtime | Python 3.11+ |
| AI client | OpenAI Python SDK |
| Model provider | GapGPT / OpenAI-compatible endpoint |
| Persistence | SQLite |
| State handling | Dedicated state manager and handlers |

### Setup

```powershell
git clone https://github.com/m-Researcher-Dev/bale-chat-bot.git
cd bale-chat-bot
python -m venv .venv
.venv\Scripts\activate
pip install balethon openai
```

Configure the bot using the settings in `config.py` or your deployment-specific configuration. Provide your own Bale bot token and AI provider key; never commit real credentials.

Run:

```powershell
python main.py
```

### Project layout

```text
.
├── main.py
├── config.py
├── gap_ai.py
├── state_manager.py
├── handlers/
└── database/
    └── flexible_db.py
```

### Security

- Keep bot tokens and API keys out of source control.
- Use a dedicated bot account and restrict administrator access.
- Back up the SQLite database before operational changes.
- Review provider quotas and data-retention requirements before deployment.

---

## 🇮🇷 معرفی فارسی

**GapGPT Multi-Chat** یک ربات چندگفت‌وگویی برای پیام‌رسان بله است. هر کاربر می‌تواند چند Thread مستقل داشته باشد و تاریخچه هر مکالمه جداگانه ذخیره می‌شود.

### امکانات

- ایجاد و مدیریت چند گفت‌وگوی مستقل برای هر کاربر
- نگهداری تاریخچه جداگانه مکالمات
- سهمیه پیام رایگان قابل تنظیم
- پنل مدیریت کاربران، آمار، مسدودسازی و ارسال همگانی
- ذخیره‌سازی SQLite با لایه مدیریت دیتابیس اختصاصی
- اتصال به مدل‌های هوش مصنوعی از طریق API سازگار با OpenAI و GapGPT

### اجرا

```powershell
git clone https://github.com/m-Researcher-Dev/bale-chat-bot.git
cd bale-chat-bot
python -m venv .venv
.venv\Scripts\activate
pip install -e .
python main.py
```

توکن ربات بله و کلید سرویس هوش مصنوعی باید با مقادیر شخصی خودتان تنظیم شوند. اطلاعات محرمانه را در GitHub قرار ندهید.

## 📄 License

See [LICENSE](LICENSE).
