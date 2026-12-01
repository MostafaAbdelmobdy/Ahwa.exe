# ☕ Ahwa.exe — AI Café Ordering & Kitchen Automation Suite

> **Automated omnichannel ordering, deterministic pricing, real-time kitchen alerts, and scheduled social marketing powered by n8n & Google Gemini.**

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![Gemini AI](https://img.shields.io/badge/Google%20Gemini-Intent%20%26%20NLP-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Meta Graph API](https://img.shields.io/badge/Meta%20Graph%20API-v21.0-0668E1?style=for-the-badge&logo=meta&logoColor=white)](https://developers.facebook.com/)
[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-E5B887?style=for-the-badge&logo=github&logoColor=140B07)](#interactive-studio-demo)

**Ahwa.exe** is a production-ready dual-workflow automation architecture designed for **Fenjan Café (Cairo)**. It transforms Facebook Messenger and Instagram Direct Messages into a fully automated ordering counter while keeping kitchen staff, inventory sheets, and social feeds synchronized in real time.

---

## 🏗️ System Architecture

The repository contains two core n8n workflows alongside an interactive single-page web studio (`index.html`):

### 1. `WF-01` — Omnichannel DM Orders (`Messenger + Instagram`)
* **Multi-Channel Ingestion:** Listens simultaneously to Facebook Page and Instagram DM webhooks (plus a manual test payload node) and normalizes incoming messages.
* **Context-Aware AI Parsing:** Fetches live menu availability and open customer carts from **Google Sheets**, then uses **Google Gemini (`gemini-3.5-flash-lite`)** to extract structured JSON intents (`greeting`, `menu`, `order`, `details`, `confirm`, `cancel`, `question`, `human`) across **English, Arabic, and Franco-Arabic**.
* **Deterministic Pricing Guardrails:** All item prices, delivery fees (`25 EGP`), operating hours (`08:00–00:00 Africa/Cairo`), and order IDs (`F-YYMMDD-XXXX`) are calculated deterministically in JavaScript—preventing LLM price hallucinations.
* **5-Branch Action Router (`Switch`):**
  1. **`confirm`:** Appends the order to Google Sheets, closes the active cart, sends an instant kitchen ticket via **Telegram**, and replies to the customer.
  2. **`cart`:** Upserts open cart items, fulfilment mode (`pickup`/`delivery`), and delivery address.
  3. **`clear`:** Wipes and closes the customer's active cart on cancellation.
  4. **`human`:** Escalates complaints or complex requests directly to staff via a dedicated **Telegram** alert bot.
  5. **`reply`:** Handles menu inquiries, greetings, and general FAQs directly.

### 2. `WF-02` — Order Status & Daily Specials (`PRO`)
* **Kitchen Status Form (`Form Trigger`):** Staff submit an `order_id`, new status (`preparing`, `ready`, `out_for_delivery`, `delivered`, `cancelled`), and an optional note. The workflow updates Google Sheets and dispatches a localized (Arabic/English) status update directly to the customer's Messenger/Instagram DM via **Meta Graph API v21.0**.
* **Daily Specials Cron (`Schedule Trigger`):** Runs automatically every day at **10:00 AM (`Africa/Cairo`)**, reads active promotions from the `Specials` tab in Google Sheets, and publishes today's offer to the Facebook Page feed.

---

## 🖥️ Interactive Studio Demo (`index.html`)

This repository includes a zero-dependency, dark-espresso interactive IDE (`index.html`) built for **GitHub Pages** that lets visitors test the entire system live:
* **Live Execution Engine:** Watch every n8n node light up in real time with millisecond execution logs and inspectable input/output JSON payloads.
* **Omnichannel DM Simulator:** Test Messenger, Instagram DM, and `TEST-1` sandbox flows in English, Arabic, or Franco-Arabic.
* **Operations & Triggers Deck:** Trigger Kitchen Status updates, inspect live Telegram bot feeds, fire the 10:00 AM Daily Specials cron, and toggle live menu item availability.
* **Live n8n Webhook Bridge:** Connect the UI directly to live n8n webhook URLs for real-world end-to-end testing.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Orchestration** | n8n (Self-hosted / Cloud) |
| **AI / NLU** | Google Gemini API (`gemini-3.5-flash-lite`) |
| **Messaging & Social** | Meta Graph API v21.0 (Messenger, Instagram DMs, Page Feed) |
| **Database & CMS** | Google Sheets (`Menu`, `Carts`, `Orders`, `Specials`) |
| **Staff Alerts** | Telegram Bot API (Kitchen & Human Escalation Bots) |
| **Frontend Showcase** | HTML5, Tailwind CSS, Vanilla JS (GitHub Pages Ready) |

---

## 🚀 Quick Start

1. **Import Workflows into n8n:**
   * Import `Ahwa.exe 1. DM Orders (Messenger + Instagram) - TRIGGERS.json` and `Ahwa.exe 2 — Order Status & Daily Specials (PRO).json` into your n8n instance.
2. **Configure Credentials:**
   * Connect your **Google Sheets OAuth2**, **Google Gemini (PaLM) API**, **Meta Graph API**, and **Telegram Bot** credentials.
3. **Launch the Interactive Showcase:**
   * Open `index.html` locally or enable **GitHub Pages** (`Settings → Pages → Deploy from main branch`) to host the interactive studio.
