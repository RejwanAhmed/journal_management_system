# Journal Management System

A web-based academic journal management system developed for the **Nazrul Studies Journal** to digitize and streamline the full lifecycle of scholarly paper submissions, peer review, and publication.

---

## 📖 Overview

The Journal Management System is a full-stack PHP/MySQL web application that replaces a manual, paper-based editorial process with an online platform. It connects authors, peer reviewers, associate editors, and the main editor in a unified role-based workflow — from initial paper submission through review, revision, and final publication.

---

## ✨ Features

### Public Site
- Browse current and previous journal issues organized by volume and issue number
- View and download published papers
- User registration and login

### Author Panel
- Submit new papers with metadata (multi-step form with file upload)
- Track submission status — new, under review, revision required, accepted, rejected
- Resubmit revised papers in response to reviewer feedback
- View all paper history and editor decisions

### Reviewer Panel
- View papers assigned for review
- Download manuscripts securely
- Submit detailed review comments and recommendations

### Associate Editor Panel
- Manage papers assigned by the main editor
- Register and invite reviewers for specific papers
- Forward decisions and reviewer feedback to the main editor

### Main Editor Panel
- Full pipeline overview — monitor all submissions across every stage
- Assign papers to associate editors
- Publish accepted papers under a specific volume and issue
- View and manage reviewer and associate editor profiles

### Email Notifications
- Automated emails via PHPMailer at key workflow stages — submission confirmation, review assignment, revision requests, and final decisions

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.3+ |
| Database | MySQL / MariaDB |
| Frontend | HTML5, CSS3, Bootstrap |
| Email | PHPMailer |
| Icons | Font Awesome 5 |

---

## 📁 Project Structure

```
journal_management_system/
├── index.php                        # Public journal homepage
├── login.php                        # Shared login page
├── register.php                     # Author registration
├── current_issue.php                # Current issue listing
├── previous_issues.php              # Past issues by volume
├── all_papers_volume_issue_wise.php # Papers filtered by volume/issue
├── view_details_user.php            # Public paper detail view
├── download_file_user.php           # Public paper download
├── db_connection.php                # Database configuration
├── journal_management_system.sql   # Full database dump
├── header.php / footer.php          # Shared layout components
├── author/                          # Author dashboard
│   ├── index.php                    # Author home
│   ├── new_paper_submission.php     # Step 1: paper submission
│   ├── new_paper_submission_step2.php # Step 2: file upload
│   ├── all_papers.php               # All submitted papers
│   ├── revision_papers.php          # Papers needing revision
│   ├── resubmission_paper.php       # Resubmission flow
│   └── ...
├── reviewer/                        # Reviewer dashboard
│   ├── assigned_papers_r.php        # Assigned papers
│   ├── view_paper_details_r.php     # Review and comment
│   └── ...
├── associative_editor/              # Associate editor panel
│   ├── new_papers_a_e.php           # Newly assigned papers
│   ├── manage_reviewers_a_e.php     # Reviewer assignment
│   ├── inform_main_editor_a_e.php   # Forward decisions
│   └── ...
└── main_editor/                     # Main editor panel
    ├── new_papers_m_e.php           # Incoming submissions
    ├── publish_paper_m_e.php        # Publish accepted papers
    ├── reviewers_info_m_e.php       # Reviewer management
    └── ...
```

---

## ⚙️ Local Setup

### Prerequisites
- PHP 7.3+
- MySQL / MariaDB

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/RejwanAhmed/journal_management_system.git
cd journal_management_system
```

**2. Set up the database**

Import `journal_management_system.sql` into your MySQL server:
```bash
mysql -u root -p < journal_management_system.sql
```

**3. Configure database connection**

Update `db_connection.php` and the role-specific copies inside each panel folder (`author/`, `reviewer/`, `associative_editor/`, `main_editor/`):
```php
<?php
    $conn = mysqli_connect("localhost", "your_db_user", "your_db_password", "journal_management_system");
?>
```

**4. Configure email (optional)**

Update SMTP credentials in each panel's `mail_sending.php` for automated email notifications.

**5. Run the project**
```bash
php -S localhost:8080
```

**6. Open in browser**

| Panel | URL |
|---|---|
| Public Site | http://localhost:8080/ |
| Author | http://localhost:8080/author/ |
| Reviewer | http://localhost:8080/reviewer/ |
| Associate Editor | http://localhost:8080/associative_editor/ |
| Main Editor | http://localhost:8080/main_editor/ |

---

## 👨‍💻 Developer

**Rejwan Ahmed**
- GitHub: [@RejwanAhmed](https://github.com/RejwanAhmed)

---

## 📄 License

This project is intended for academic and institutional use. All rights reserved.
