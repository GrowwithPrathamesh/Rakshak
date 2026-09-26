# 🛡️ RAKSHAK — Citizen–Police Complaint & Safety Platform

> **RAKSHAK** (रक्षक — *Protector*) is a Django-based web platform designed to connect citizens with authorized police users through a centralized complaint management system.

Citizens can report incidents using **text, audio, or video**, attach supporting evidence, and track complaint progress. Authorized police users can review complaints, access submitted evidence, and update complaint status through a dedicated dashboard.

---

## 🏆 Achievement

🥇 **1st Place — Project Evaluation**
💰 **Awarded ₹5,000**

---

## ✨ Key Features

### 👤 Citizen Portal

* Citizen registration and login
* OTP-based email verification
* Citizen profile management
* Profile photo and identity-document upload
* Submit complaints using:

  * 📝 Text
  * 🎙️ Audio
  * 🎥 Video
* Upload supporting images, audio, video and documents
* Select complaint category
* Set complaint priority:

  * 🔴 High
  * 🟡 Medium
  * 🟢 Low
* Track complaint status
* Forgot-password functionality

### 👮 Police Portal

* Dedicated police registration and login
* Official ID-card upload
* Police station and rank details
* Dedicated complaint management dashboard
* View incoming complaints
* View complete complaint details
* Access submitted evidence
* Update complaint status

### 📋 Complaint Management

Each complaint can contain:

* Complaint description
* Complaint category
* Priority level
* Submission date
* Citizen information
* Supporting evidence
* Current complaint status

### 🔄 Complaint Status

```text
New
 ↓
In Progress
 ↓
Resolved
```

Complaints can also be marked as:

```text
Rejected
```

---

## 🧠 How RAKSHAK Works

```text
                 CITIZEN
                    │
                    ▼
             Register / Login
                    │
                    ▼
            Submit Complaint
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
        Text      Audio     Video
          │         │         │
          └─────────┼─────────┘
                    ▼
          Add Supporting Evidence
                    │
                    ▼
           Complaint Submitted
                    │
                    ▼
          ┌──────────────────┐
          │ Police Dashboard │
          └────────┬─────────┘
                   │
                   ▼
           Review Complaint
                   │
                   ▼
          Update Complaint Status
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
    Resolved    Rejected   In Progress
```

---

## 🏗️ System Architecture

```text
┌──────────────────┐
│     CITIZEN      │
└────────┬─────────┘
         │
         ▼
┌────────────────────────────┐
│       DJANGO WEB APP       │
├────────────────────────────┤
│ Authentication             │
│ Complaint Management       │
│ User Management            │
│ File & Media Handling      │
└─────────────┬──────────────┘
              │
       ┌──────┴──────┐
       ▼             ▼
┌────────────┐  ┌────────────┐
│  CITIZEN   │  │   POLICE   │
│   MODULE   │  │   MODULE   │
└─────┬──────┘  └─────┬──────┘
      │                │
      └────────┬───────┘
               ▼
       ┌───────────────┐
       │   COMPLAINT   │
       │    MODULE     │
       └───────┬───────┘
               ▼
        ┌────────────┐
        │  DATABASE  │
        └────────────┘
```

---

## 🛠️ Tech Stack

| Layer           | Technology              |
| --------------- | ----------------------- |
| Backend         | Python, Django 5.2      |
| Frontend        | HTML5, CSS3, JavaScript |
| Database        | SQLite                  |
| Email & OTP     | Gmail SMTP              |
| File Handling   | Django Media Storage    |
| Version Control | Git & GitHub            |

---

## 📂 Project Structure

```text
RAKSHAK/
│
├── RAKSHAK/          # Core project configuration
├── citizen/          # Citizen functionality
├── police/           # Police functionality
├── complaint/        # Complaint management
├── issue/            # Policy & information content
│
├── templates/        # HTML templates
├── static/           # CSS, JavaScript & assets
├── media/            # Uploaded media
│
├── requirements.txt
└── manage.py
```

---

## 🎯 Core Modules

### 👤 Citizen Module

Handles citizen registration, authentication, profile management, identity information and complaint submission.

### 👮 Police Module

Provides authorized police users with a dedicated dashboard to view, review and manage submitted complaints.

### 📋 Complaint Module

Manages complaint creation, categories, priorities, supporting evidence and complaint status tracking.

### 📄 Issue Module

Manages platform information and policy-related content.

---

## 🌟 Project Highlights

* 📱 **Multi-format complaint submission** — Text, Audio & Video
* 📎 **Evidence management** — Images, Audio, Video & Documents
* 👤 **Separate citizen and police workflows**
* 📊 **Centralized complaint management**
* 🔄 **Complaint status tracking**
* 🔐 **OTP-based email verification**
* 🏆 **1st Place Project Evaluation**
* 💰 **₹5,000 Award**

---

## 🏆 Recognition

**RAKSHAK secured 1st place in the project evaluation and received a ₹5,000 award.**

The project demonstrates a complete digital complaint-management workflow connecting **citizens, complaints, supporting evidence and authorized police users** through a centralized Django-based web platform.
