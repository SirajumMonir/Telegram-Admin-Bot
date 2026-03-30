# 🚀 Day 6: Real-Time Admin Notification System (Telegram Bot Integration)

## 📌 Project Overview
Building upon the dynamic AI auto-responder from Day 5, today's objective was to create a real-time monitoring system for administrators. Instead of manually checking the database (Google Sheets) for new survey responses, the n8n automation now instantly pushes a formatted, dynamic alert to a custom Telegram Bot on my phone the exact second a user completes the survey and receives their AI-generated email.

## ⚙️ Tech Stack & Architecture
* **Integration:** Telegram Bot API
* **Logic:** Workflow Convergence (Merging parallel data pathways)
* **Data Handling:** Dynamic parameter passing (JSON expressions)

## 🧠 What I Learned Today
* **API Authentication:** Successfully created a Telegram Bot via BotFather and securely connected it to n8n using an HTTP API Access Token.
* **Data Routing & Chat IDs:** Learned how to pinpoint exact delivery destinations within a massive platform by extracting and utilizing a unique Telegram Chat ID.
* **Dynamic Messaging:** Passed dynamic payload data (e.g., `{{$json["Full Name"]}}` and Sleep Ratings) from previous nodes directly into the Telegram message body.
* **Workflow Convergence:** Designed a convergent architecture where multiple divergent logical paths (Good Sleep vs. Poor Sleep) merge back into a single notification node, ensuring all variations trigger the admin alert without duplicating nodes.
