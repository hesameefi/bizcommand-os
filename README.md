# 🚀 BizCommand OS — AI-Powered Personal Operating System

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-14.2-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?logo=tailwind-css)](https://tailwindcss.com/)

**BizCommand OS** is a unified, single-operator AI business command center designed for solopreneurs, creators, and developers. It consolidates all scattered tools, messages, client funnels, finances, content calendars, and AI agents into one high-performance live dashboard.

---

## 🇮🇷 راهنمای فارسی (Persian Documentation)

### 📌 سیستم‌عامل هوشمند مدیریت کسب‌وکار (BizCommand OS)
این سیستم به شما اجازه می‌دهد تمام بخش‌های کسب‌وکار یک‌نفره یا آژانس خود را از طریق یک اتاق فرمان تحت‌وب و مجهز به ایجنت‌های هوش مصنوعی مدیریت کنید.

### 🌟 بخش‌های اصلی دشبورد:
1. **`/comms` (صندوق ورودی یکپارچه)**: مدیریت پیام‌ها، ایمیل‌ها و اعلانات Slack در یک محیط واحد.
2. **`/funnel` (قیف فروش و CRM)**: پیگیری لیدها، مدیریت مشتریان و وضعیت پروژه‌ها.
3. **`/finances` (امور مالی)**: داشبورد حسابداری، محاسبه درآمدها و هزینه‌ها (با قابلیت اتصال به Stripe).
4. **`/social` & `/content` (مدیریت محتوا)**: تقویم انتشار محتوا و رشد شبکه‌های اجتماعی (اینستاگرام، یوتیوب، توییتر).
5. **`/agents` (دپارتمان ایجنت‌های هوش مصنوعی)**: ایجنت‌های هوشمند خودکار که وظایف مختلف کسب‌وکار را اجرا می‌کنند (`run()`).
6. **`/brain` (گراف دانش - G-Brain)**: تبدیل مستندات متنی شرکت به حافظه مشترک هوش مصنوعی (Vector Embeddings & Knowledge Graph).

---

### 💻 نحوه نصب و اجرا (Quick Start Guide)

پیش‌نیازها: نصب بودن **Node.js 18+** روی سیستم.

```bash
# ۱. کلون کردن مخزن
git clone https://github.com/hesameefi/bizcommand-os.git
cd bizcommand-os

# ۲. نصب پکیج‌ها
npm install

# ۳. تنظیم فایل متغیرهای محیطی (اختیاری)
cp .env.example .env.local

# ۴. اجرای سرور توسعه
npm run dev
```

پس از اجرا، مرورگر خود را باز کرده و به آدرس زیر بروید:
👉 **`http://localhost:4100`**

---

### 🔐 امنیت و توکن دسترسی (Production Access Token)

در محیط سرور و پروداکشن، سیستم به‌صورت خودکار محافظت می‌شود. برای تنظیم کلید دسترسی رمزنگاری‌شده:

```bash
openssl rand -hex 32
```
مقدار خروجی را در فایل `.env.local` در کلید زیر قرار دهید:
`FOUNDER_OS_ACCESS_TOKEN=your_generated_secret_token`

---

## 🇬🇧 English Documentation

### 🚀 Overview
BizCommand OS turns the tabs, tools, and mental overhead of running a solo business into one live dashboard: unified comms, client funnel CRM, social growth, finances, a knowledge graph, and a roster of named AI agents that each own a real job.

### 🏗 Architecture
- **Framework**: Next.js 14 (App Router, Server Components) + TypeScript
- **Styling**: Tailwind CSS (Monolith dark theme)
- **Database**: SQLite (`better-sqlite3`) pre-seeded with realistic data out of the box
- **Validation**: Zod schema validation on every database boundary
- **AI SDK**: Vercel AI SDK integration for multi-agent workflows
- **Knowledge Base**: G-Brain Markdown embedding vector graph (`/brain`)

### ⚡ Scripts
```bash
npm run dev        # Run dev server on http://localhost:4100
npm run build      # Production build
npm start          # Run production build
npm test           # Run Vitest test suite
npm run typecheck  # Run TypeScript checks
npm run seed       # Re-seed SQLite database
```

---

## 👤 Author & License
Developed and customized by **Hesam** ([@hesameefi](https://github.com/hesameefi)).  
Licensed under the [MIT License](LICENSE).
