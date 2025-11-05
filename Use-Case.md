# 🧩 Use Case Diagram Explanation – Tutoring Platform

---

## 1. Overview
The **Tutoring Platform** facilitates smooth interaction between **Guardians (parents)** and **Tutors** by enabling both parties to connect, manage tuition requests, and track application progress.  
The system ensures secure access through **login/signup** features and supports two major user roles — **Guardian** and **Tutor**, each having distinct yet interconnected functionalities.

---

## 2. Actors

### 👨‍👩‍👧 Guardian
The Guardian represents parents or individuals seeking tutors for students.

**Key responsibilities:**
- Managing their account and student details  
- Posting tuition requests  
- Reviewing tutor applications  
- Hiring tutors and providing feedback  

### 👨‍🏫 Tutor
The Tutor represents individuals offering teaching services.

**Key responsibilities:**
- Managing personal account and profile information  
- Browsing tuition/job listings  
- Applying for suitable tuition opportunities  
- Tracking application status  

---

## 3. Common Use Cases

### 1. Login
**Description:** Allows users (both Guardian and Tutor) to securely access their accounts.  
**Actors:** Guardian, Tutor  
**Includes:** Authentication and session validation processes.  
**Goal:** Ensure only registered users can access personalized features.

### 2. Signup
**Description:** Enables new users to register by creating an account.  
**Actors:** Guardian, Tutor  
**Includes:** Validation of email, password, and profile details.  
**Goal:** Add new users to the platform’s database.

---

## 4. Guardian Use Cases

### 3. Manage Account
**Description:** Guardians can update their personal information, password, or contact details.  
**Goal:** Keep user profile information accurate and secure.

### 4. Add/Update Student Info
**Description:** Guardians can input or edit student data like grade level, subjects, and learning preferences.  
**Goal:** Help tutors view accurate student requirements.

### 5. Post Tuition Request
**Description:** Guardians post new tuition requirements with details such as subject, schedule, and preferred location.  
**Goal:** Advertise open tuition opportunities to tutors.

### 6. Search & Browse Tutors
**Description:** Guardians can view tutor profiles, filter by subject, experience, or location.  
**Goal:** Identify potential tutors matching their student’s needs.

### 7. Review Tutor Applications
**Description:** Guardians can view applications received from tutors and compare profiles.  
**Goal:** Assess which tutor best fits the tuition request.

### 8. Select/Hire Tutor
**Description:** Guardian selects or hires a tutor from the list of applicants.  
**Interacts with:** “Apply to Tuitions” (Tutor Use Case).  
**Goal:** Finalize a tutor for the posted tuition.

### 9. Leave Tutor Feedback/Review
**Description:** Guardians provide feedback and ratings for hired tutors.  
**Goal:** Improve accountability and help future guardians choose quality tutors.

---

## 5. Tutor Use Cases

### 10. Manage Account
**Description:** Tutors can manage profile information such as subjects taught, qualifications, and rates.  
**Goal:** Maintain a professional and updated profile visible to guardians.

### 11. Browse Job Board
**Description:** Tutors can view all posted tuition requests from guardians.  
**Extends:** “Filter & Job Board.”  
**Goal:** Identify relevant tuition opportunities.

### 12. Filter & Job Board
**Description:** Tutors can filter tuition listings by subject, location, pay rate, and time schedule.  
**Extends:** “Browse Job Board.”  
**Goal:** Simplify the search for suitable tuition jobs.

### 13. Apply to Tuitions
**Description:** Tutors can apply for specific tuition posts they are interested in.  
**Includes:** “View Application Status.”  
**Extends:** “Filter & Job Board.”  
**Goal:** Connect tutors with guardians for available tutoring opportunities.

### 14. View Application Status
**Description:** Tutors track whether their applications are pending, accepted, or rejected.  
**Goal:** Keep tutors informed about their application progress.

---

## 6. Relationships and Interactions

| **Relationship Type** | **Description** | **Example** |
|------------------------|-----------------|--------------|
| `<<include>>` | Indicates mandatory dependency where one use case always uses another. | Login `<<include>>` Signup |
| `<<extends>>` | Represents optional or conditional behavior. | “Filter & Job Board” `<<extends>>` “Browse Job Board” |
| `<<interacts with>>` | Indicates collaboration between actors or cross-functional cases. | Guardian “Select/Hire Tutor” interacts with Tutor “Apply to Tuitions” |

---
