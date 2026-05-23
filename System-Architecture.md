# System Architecture

## AI Telegram Delivery Verification Bot

---

# 1. Overview

This project is an intelligent logistics workflow system using Telegram Bot, OCR, and customer verification.

The system allows delivery staff to:
- Upload package images
- Detect customer phone numbers automatically
- Verify customer identity
- Collect customer GPS location
- Send information to admin group

---

# 2. Architecture Diagram

```text
+-------------------+
| Delivery Staff    |
| Upload Package    |
| Photo to Bot      |
+---------+---------+
          |
          v
+-------------------+
| Telegram Bot      |
| Python Bot API    |
+---------+---------+
          |
          v
+-------------------+
| OCR Engine        |
| EasyOCR + OpenCV  |
+---------+---------+
          |
          v
+-------------------+
| Phone Extraction  |
| Regex Validation  |
+---------+---------+
          |
          v
+-------------------+
| Telegram Group    |
| Admin Notification|
+---------+---------+
          |
          v
+-------------------+
| Customer Clicks   |
| Telegram Link     |
+---------+---------+
          |
          v
+-------------------+
| Phone Verification|
| Telegram Contact  |
+---------+---------+
          |
          v
+-------------------+
| GPS Location      |
| Collection        |
+---------+---------+
          |
          v
+-------------------+
| Delivery Admin    |
| Receives Location |
+-------------------+
```

---

# 3. Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| OCR | EasyOCR |
| Image Processing | OpenCV |
| Bot Framework | python-telegram-bot |
| Database | MySQL / PostgreSQL |
| Platform | Telegram Bot API |

---

# 4. Main Workflow

1. Delivery staff uploads package image
2. OCR scans phone number
3. Bot extracts customer phone number
4. Bot sends notification to admin group
5. Customer opens verification link
6. Customer shares Telegram contact
7. Bot verifies customer identity
8. Customer sends GPS location
9. Admin receives customer location

---

# 5. Security Features

- Phone verification
- Telegram contact validation
- Regex number filtering
- Admin group monitoring
- Secure verification links

---

# 6. Future Improvements

- AI Khmer OCR
- Real-time package tracking
- Web admin dashboard
- Firebase notifications
- QR code support
- Cloud storage integration

---

# 7. Conclusion

This system combines OCR, Telegram automation, customer verification, and GPS tracking into one intelligent logistics workflow.
