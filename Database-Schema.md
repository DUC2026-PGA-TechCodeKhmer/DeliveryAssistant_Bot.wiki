# Database Schema

## AI Telegram Delivery Verification Bot

---

# 1. Database Tables

## USERS

| Field | Type | Description |
|---|---|---|
| id | INT PK | User ID |
| telegram_id | BIGINT | Telegram User ID |
| full_name | VARCHAR(255) | Customer Name |
| phone_number | VARCHAR(20) | Verified Phone Number |
| created_at | TIMESTAMP | Register Date |

---

## PACKAGES

| Field | Type | Description |
|---|---|---|
| id | INT PK | Package ID |
| detected_phone | VARCHAR(20) | OCR Phone Number |
| image_file | TEXT | Package Image |
| status | VARCHAR(50) | Pending / Verified |
| created_at | TIMESTAMP | Upload Date |

---

## VERIFICATIONS

| Field | Type | Description |
|---|---|---|
| id | INT PK | Verification ID |
| package_id | INT FK | Related Package |
| user_id | INT FK | Related Customer |
| verification_status | BOOLEAN | Success / Failed |
| verified_at | TIMESTAMP | Verification Time |

---

## LOCATIONS

| Field | Type | Description |
|---|---|---|
| id | INT PK | Location ID |
| user_id | INT FK | Customer Reference |
| latitude | DECIMAL(10,7) | Latitude |
| longitude | DECIMAL(10,7) | Longitude |
| google_maps_url | TEXT | Google Maps URL |
| created_at | TIMESTAMP | Shared Time |

---

# 2. ER Diagram

```text
           +----------------+
           |     USERS      |
           +----------------+
           | PK id          |
           | telegram_id    |
           | full_name      |
           | phone_number   |
           | created_at     |
           +----------------+
                    |
                    |
                    v
         +----------------------+
         |    VERIFICATIONS     |
         +----------------------+
         | PK id                |
         | FK package_id        |
         | FK user_id           |
         | verification_status  |
         | verified_at          |
         +----------------------+
                    ^
                    |
                    |
           +----------------+
           |    PACKAGES    |
           +----------------+
           | PK id          |
           | detected_phone |
           | image_file     |
           | status         |
           | created_at     |
           +----------------+

                    |
                    |
                    v

           +----------------+
           |   LOCATIONS    |
           +----------------+
           | PK id          |
           | FK user_id     |
           | latitude       |
           | longitude      |
           | google_maps_url|
           | created_at     |
           +----------------+
```

---

# 3. Relationships

## USERS → VERIFICATIONS
One user can have many verifications.

## PACKAGES → VERIFICATIONS
One package can be linked to verification records.

## USERS → LOCATIONS
One user can share multiple locations.

---

# 4. Suggested Database

Recommended databases:
- MySQL
- PostgreSQL
- MariaDB

---

# 5. Future Database Improvements

- Delivery history table
- Driver management
- Notification logs
- Package tracking history
- Audit logs
