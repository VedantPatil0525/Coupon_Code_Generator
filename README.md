# 🎁 Automated Coupon Code Generator & Email System (n8n)

![n8n](https://img.shields.io/badge/Automation-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Database-Google%20Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Email-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![JavaScript](https://img.shields.io/badge/Logic-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Automation](https://img.shields.io/badge/Workflow-Automation-blueviolet?style=for-the-badge)

---

## 🚀 Overview
This project is an **automated coupon generation and distribution system** built using **n8n**. It reads customer data from Google Sheets, generates personalized coupon codes, logs them, and sends beautifully designed emails to users.

The workflow is designed for **marketing automation**, enabling businesses to deliver **targeted discounts** efficiently.

---

## ⚙️ Features

📅 Automated Scheduling – Runs daily at a fixed time \
📊 Google Sheets Integration – Reads and logs data \
🎯 Smart Filtering – Targets only eligible users \
🎟️ Dynamic Coupon Generation – Personalized & random patterns \
⏳ Expiry & Reminder Logic – Time-based coupon lifecycle \
📧 Email Automation – Sends styled HTML emails \
📌 Manual Trigger Support – For testing workflows

---

## 🧠 Workflow Architecture
```text
[Trigger]
   ↓
(Read Google Sheet)
   ↓
(Filter Eligible Users)
   ↓
(Prepare Coupon Config)
   ↓
(Generate Coupon Code)
   ↓
(Format Coupon Record)
   ↓
(Log to Google Sheet)
   ↓
(Send Email to User)
```

---

## 🔄 Workflow Breakdown

1. Trigger

Daily Scheduler → Runs at 9 AM \
Manual Trigger → For testing

2. Read Customer Data

Fetches user data from Google Sheets \
Sheet contains:
- Name
- Email
- Discount Percent
- Status
- Opt-in flag

3. Filter Eligible Users

Only users meeting these conditions are processed: \
✅ Email is not empty \
✅ User opted-in = "Yes" \
❌ Status is NOT "ACTIVE"

4. Prepare Coupon Configuration

Sets:
- User details
- Discount percentage
- Coupon type (PERSONALIZED)
- Validity duration
- Reminder timing
- Store URL

5. Generate Coupon Code

Custom JavaScript logic: \
Uses:
- User initials
- Email prefix
- Random strings
- Timestamp

Multiple patterns like:
- SAVEABC1234
- EMAILOFF20
- VIPX9K220
- FLASHABCDE

Also generates:
- Expiry time
- Reminder time

6. Format Coupon Record

Standardizes output fields:
- Coupon code
- User details
- Discount
- Created & expiry timestamps
- Usage limits

7. Log Coupon to Google Sheets

Stores generated coupons in a separate sheet:
- CouponCode
- UserEmail
- Discount
- Status
- Expiry

8. Send Email to Customer

Sends rich HTML emails: \
🎁 Coupon email \
⏰ Reminder email (planned logic) \
😔 Expiry notification (planned logic)

Includes:
- Coupon code
- Discount
- Expiry time
- CTA button (Shop Now)

---

## 🛠️ Tech Stack

- n8n – Workflow automation
- Google Sheets API – Data storage
- Gmail API – Email delivery
- JavaScript – Coupon generation logic

---

## 📸 Screenshots

<p align="center">
  <img src="screenshots/Workflow.png" width="45%" />
  <img src="screenshots/Coupon.png" width="45%" />
</p>

<p align="center">
  <img src="screenshots/Reminder.png" width="45%" />
  <img src="screenshots/Expiry.png" width="45%" />
</p>

---

## 📦 Setup Instructions
1. Import Workflow \
Open n8n \
Import JSON file \
Upload this workflow file

2. Configure Credentials \
Set up: \
✅ Google Sheets OAuth \
✅ Gmail OAuth

3. Update Sheet IDs \
Replace: \
documentId \
sheetName \
with your own Google Sheets data

4. Customize Fields \
Modify: \
Discount percentage \
Validity hours \
Email template \
Store URL

5. Activate Workflow \
Enable Daily Scheduler \
Or test using Manual Trigger

---

## 📊 Use Cases

- E-commerce promotions
- Personalized marketing campaigns
- Flash sales automation
- Customer retention strategies

---

## 🔮 Future Improvements

🔔 WhatsApp/SMS integration \
📈 Analytics dashboard \
🤖 AI-based discount optimization \
🔄 Coupon usage tracking system \
🎯 Customer segmentation

---

## 👨‍💻 Author

Vedant Patil \
AI & Data Science Engineer

---

## ⭐ Support

If you like this project: \
⭐ Star the repo \
🍴 Fork it \
🤝 Contribute