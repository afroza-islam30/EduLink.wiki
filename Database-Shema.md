<img width="1024" height="1536" alt="schema" src="https://github.com/user-attachments/assets/349b1621-3578-4f30-8dbf-a22fa6725a81" />



















# 🧩 EduLink Platform – Database Tables Overview

| Table | Purpose |
|--------|----------|
| **user** | Stores general account details for both guardians and tutors |
| **guardian** | Represents parents or guardians who post tuition requests |
| **tutor** | Represents registered tutors available for hire |
| **student** | Holds information about students linked to guardians |
| **tuition_request** | Tuition requirements posted by guardians |
| **application** | Tutor applications to tuition requests |
| **review** | Stores feedback and ratings from guardians to tutors |

---

## 👤 Table: user
Stores shared account information for both guardians and tutors.

| Column | Details |
|---------|----------|
| **user_id** | PK, Auto Increment |
| **name** | Required |
| **email** | Unique, required |
| **password** | Encrypted password |
| **phone** | Unique, required |
| **address** | Optional address |
| **role** | Enum: guardian / tutor |
| **created_at** | Timestamp (auto) |
| **updated_at** | Timestamp (auto update) |

---

## 🧑‍👩‍👧 Table: guardian
Represents guardians who manage students and create tuition requests.

| Column | Details |
|---------|----------|
| **guardian_id** | PK, Auto Increment |
| **user_id** | FK → user.user_id |
| **relationship_to_student** | Required (e.g., parent, sibling) |
| **created_at** | Timestamp |
| **updated_at** | Timestamp |

---

## 🎓 Table: student
Stores student details under each guardian.

| Column | Details |
|---------|----------|
| **student_id** | PK, Auto Increment |
| **guardian_id** | FK → guardian.guardian_id |
| **name** | Required |
| **grade** | Required |
| **subjects** | Comma-separated subject list |
| **created_at** | Timestamp |
| **updated_at** | Timestamp |

---

## 👨‍🏫 Table: tutor
Information about registered tutors.

| Column | Details |
|---------|----------|
| **tutor_id** | PK, Auto Increment |
| **user_id** | FK → user.user_id |
| **qualification** | Educational background |
| **experience** | Years of experience |
| **subjects** | Subjects taught |
| **hourly_rate** | Default: 0 |
| **is_active** | Tutor available? (true/false) |
| **created_at** | Timestamp |
| **updated_at** | Timestamp |

---

## 📄 Table: tuition_request
Details of tuition requests made by guardians.

| Column | Details |
|---------|----------|
| **request_id** | PK, Auto Increment |
| **guardian_id** | FK → guardian.guardian_id |
| **student_id** | FK → student.student_id |
| **subject** | Required |
| **location** | Required |
| **schedule_time** | Date/time of class |
| **budget** | Optional |
| **status** | Enum: open / matched / closed |
| **created_at** | Timestamp |
| **updated_at** | Timestamp |

---

## 📨 Table: application
Tutor applications for tuition requests.

| Column | Details |
|---------|----------|
| **application_id** | PK, Auto Increment |
| **tutor_id** | FK → tutor.tutor_id |
| **request_id** | FK → tuition_request.request_id |
| **message** | Application note or cover message |
| **status** | Enum: pending / accepted / rejected |
| **date_applied** | Timestamp |
| **updated_at** | Timestamp |

---

## ⭐ Table: review
Stores feedback from guardians about tutors.

| Column | Details |
|---------|----------|
| **review_id** | PK, Auto Increment |
| **guardian_id** | FK → guardian.guardian_id |
| **tutor_id** | FK → tutor.tutor_id |
| **rating** | Integer (1–5) |
| **feedback** | Optional text |
| **date_posted** | Timestamp |

---

## 🔗 Relationships Overview

| From | Relation | To |
|-------|-----------|----|
| **user.user_id** | 1-to-1 | guardian.user_id / tutor.user_id |
| **guardian.guardian_id** | 1-to-many | student.guardian_id |
| **guardian.guardian_id** | 1-to-many | tuition_request.guardian_id |
| **tutor.tutor_id** | 1-to-many | application.tutor_id |
| **tuition_request.request_id** | 1-to-many | application.request_id |
| **guardian.guardian_id** | 1-to-many | review.guardian_id |
| **tutor.tutor_id** | 1-to-many | review.tutor_id |


















🧩 EduLink Platform – Database Tables Overview
<html>
<body>
<!--StartFragment--><html><head></head><body>
Table | Purpose
-- | --
user | Stores general account details for both guardians and tutors
guardian | Represents parents or guardians who post tuition requests
tutor | Represents registered tutors available for hire
student | Holds information about students linked to guardians
tuition_request | Tuition requirements posted by guardians
application | Tutor applications to tuition requests
review | Stores feedback and ratings from guardians to tutors

</body></html><!--EndFragment-->
</body>
</html>


👤 Table: user

Stores shared account information for both guardians and tutors.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Column | Details
-- | --
user_id | PK, Auto Increment
name | Required
email | Unique, required
password | Encrypted password
phone | Unique, required
address | Optional address
role | Enum: guardian / tutor
created_at | Timestamp (auto)
updated_at | Timestamp (auto update)

</body></html><!--EndFragment-->
</body>
</html>

🧑‍👩‍👧 Table: guardian

Represents guardians who manage students and create tuition requests.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Column | Details
-- | --
guardian_id | PK, Auto Increment
user_id | FK → user.user_id
relationship_to_student | Required (e.g., parent, sibling)
created_at | Timestamp
updated_at | Timestamp

</body></html><!--EndFragment-->
</body>
</html>

🎓 Table: student

Stores student details under each guardian.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Column | Details
-- | --
student_id | PK, Auto Increment
guardian_id | FK → guardian.guardian_id
name | Required
grade | Required
subjects | Comma-separated subject list
created_at | Timestamp
updated_at | Timestamp

</body></html><!--EndFragment-->
</body>
</html>   

👨‍🏫 Table: tutor

Information about registered tutors.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Column | Details
-- | --
tutor_id | PK, Auto Increment
user_id | FK → user.user_id
qualification | Educational background
experience | Years of experience
subjects | Subjects taught
hourly_rate | Default: 0
is_active | Tutor available? (true/false)
created_at | Timestamp
updated_at | Timestamp

</body></html><!--EndFragment-->
</body>
</html>


📄 Table: tuition_request

Details of tuition requests made by guardians.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Column | Details
-- | --
request_id | PK, Auto Increment
guardian_id | FK → guardian.guardian_id
student_id | FK → student.student_id
subject | Required
location | Required
schedule_time | Date/time of class
budget | Optional
status | Enum: open / matched / closed
created_at | Timestamp
updated_at | Timestamp

</body></html><!--EndFragment-->
</body>
</html>

📨 Table: application

Tutor applications for tuition requests.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Column | Details
-- | --
application_id | PK, Auto Increment
tutor_id | FK → tutor.tutor_id
request_id | FK → tuition_request.request_id
message | Application note or cover message
status | Enum: pending / accepted / rejected
date_applied | Timestamp
updated_at | Timestamp

</body></html><!--EndFragment-->
</body>
</html>

⭐ Table: review

Stores feedback from guardians about tutors.
<html>
<body>
<!--StartFragment--><html><head></head><body>
Column | Details
-- | --
review_id | PK, Auto Increment
guardian_id | FK → guardian.guardian_id
tutor_id | FK → tutor.tutor_id
rating | Integer (1–5)
feedback | Optional text
date_posted | Timestamp

</body></html><!--EndFragment-->
</body>
</html>

🔗 Relationships Overview
<html>
<body>
<!--StartFragment--><html><head></head><body>
From | Relation | To
-- | -- | --
user.user_id | 1-to-1 | guardian.user_id / tutor.user_id
guardian.guardian_id | 1-to-many | student.guardian_id
guardian.guardian_id | 1-to-many | tuition_request.guardian_id
tutor.tutor_id | 1-to-many | application.tutor_id
tuition_request.request_id | 1-to-many | application.request_id
guardian.guardian_id | 1-to-many | review.guardian_id
tutor.tutor_id | 1-to-many | review.tutor_id

</body></html><!--EndFragment-->
</body>
</html>