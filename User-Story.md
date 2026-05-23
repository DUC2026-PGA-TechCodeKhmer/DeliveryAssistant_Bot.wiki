# Sotfware Requirements Specification(SRS)
Date: May 23th, 2026  

---

# Persona: Warehouse Staff

- NOK Sreylinh: Warehouse staff wants a faster way to contact customers after receiving packages in the warehouse.

- BORN CHANTHA: Warehouse staff spends too much time manually typing customer phone numbers into Telegram.

- PHOL Pheas: Warehouse staff wants the system to automatically detect phone numbers from package images using OCR technology.

---

# Persona: Delivery Driver

- THAI Phanet: Delivery driver wants customers to send GPS location directly through Telegram Bot.

- THA Channthy: Delivery driver wants an easier way to notify customers when arriving at the destination.

- PHOL Pheas: Delivery driver wants proof-of-delivery photo sharing to reduce customer disputes.

---

# Persona: Customer

- THAI Phanet: Customer wants a simple way to share delivery location through Telegram.

- THA Channthy: Customer wants real-time notifications when the delivery driver arrives.

- NOK Sreylinh: Customer wants options to tell the driver whether to wait, leave the package outside, or leave it inside the house.

---

# Feature Summary

## Warehouse Staff Features
- Upload package images
- OCR phone number detection
- Automatic Telegram customer link generation
- Admin notification system

---

## Delivery Driver Features
- Receive customer GPS location
- Open Google Maps directly
- Delivery status update
- Arrival notification system
- Upload proof-of-delivery photos

---

## Customer Features
- Telegram phone verification
- Share live GPS location
- Receive delivery alerts
- Select delivery instructions
- Receive package confirmation photos

---

# Key Problems Identified

- Manual customer communication is slow
- Drivers often cannot find customer locations
- Customers are unaware when drivers arrive
- Delivery disputes happen without proof photos
- Delivery workflow is not automated

---

# Proposed Solution

Develop an AI Telegram Delivery Assistant Bot that:
- Automates customer communication
- Uses OCR to detect phone numbers
- Collects customer GPS locations
- Sends real-time delivery notifications
- Supports proof-of-delivery image uploads
- Improves delivery workflow efficiency
