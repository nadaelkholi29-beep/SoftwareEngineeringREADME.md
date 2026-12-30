# SoftwareEngineeringREADME.md
# Humanitarian Aid System (KOPO) 🤝📦

A lightweight, terminal-compatible software application developed from scratch to streamline emergency relief distribution, prevent aid duplication, and manage beneficiary requests.

Built as a fulfillment for the **Software Engineering / Web Engineering Course Project** at the **Islamic University of Gaza (IUG)** under the supervision of **Dr. Abdul Karim Al-Ashqar**.

---

## 📌 Project Overview
The **Humanitarian Aid System (KOPO)** addresses critical logistical challenges in humanitarian distribution by connecting beneficiaries and relief officers through a transparent, role-based platform. 

### Key Features:
* **Use Case 1 (User Authentication):** Secure registration and login enforcing SHA-256 password hashing.
* **Use Case 2 (Aid Request &amp; Distribution):** Beneficiaries submit relief requests (Food, Medical, Hygiene); field officers review and approve package distribution.
* **Boundary-Control-Entity (BCE) Architecture:** Clean separation between CLI UI, controllers, entities, and database storage.
* **Zero External Frameworks:** Built 100% from scratch using standard Python libraries and embedded SQLite.

---

## 🏗️ Architectural Design (BCE Pattern)

```

[Boundary: CLI UI Layer] │ ▼ [Control: Auth &amp; Aid Managers] │ ├──► [Entities: User, AidRequest] │ ▼ [Database: SQLite Database (kopo\_aid\_system.db)]

```

---

## 🚀 Getting Started

### Prerequisites
* **Python 3.8+** installed on your system.
* No external packages required (`pip install` not needed).

### Installation &amp; Execution
1. **Clone the repository:**
   ```bash
   git clone [suspicious link removed]
   cd KOPO-Humanitarian-Aid-System

```

1. **Run the application:**

```
python main.py

```

---

## 🛠️ Technology Stack

* **Language:** Python 3.x (Standard Library)
* **Database:** SQLite (`sqlite3`)
* **Security:** `hashlib` (SHA-256)
* **Architecture:** Boundary-Control-Entity (BCE) Pattern

---

## 📁 Repository Structure

```
├── main.py                   # Complete Python application source code
├── kopo_aid_system.db        # SQLite database (auto-generated on execution)
└── README.md                 # Project documentation and guide

```

---

## 👨‍💻 Author &amp; Course Info

* **Course:** Software Engineering / Web Engineering
* **Institution:** Islamic University of Gaza (IUG)
* **Instructor:** Dr. Abdul Karim Al-Ashqar
