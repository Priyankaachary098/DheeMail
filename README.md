# DheeMail

A full-stack web mail application built with **Django**. Registered users can send and receive messages inside the app, with To/CC/BCC recipients, attachments, threaded replies, labels and search.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Django](https://img.shields.io/badge/Django-5.x-092E20)
![Database](https://img.shields.io/badge/Database-SQLite-lightgrey)
![License](https://img.shields.io/badge/License-MIT-green)

> **Note:** DheeMail is an internal messaging system modeled on how email works. Messages are exchanged between users registered in the app. It does not send through external SMTP servers.

## Features

**Accounts**
- Sign up, log in and log out with Django's authentication system and a custom user model
- Profile picture (avatar) upload and account management page
- Password change support

**Composing mail**
- Send to other users by username or email address
- To, CC and BCC recipients
- Multiple file attachments (25 MB limit per file)
- Draft autosave while typing
- Reply, Reply All and Forward with quoted original message

**Managing mail**
- Inbox, Sent, Drafts and Starred views with pagination
- Mark as read/unread and star/unstar
- Delete emails per user (deleting for one user does not remove it for others)
- Custom labels: create, delete, and apply labels to emails
- Live search across emails
- Threaded conversations

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python, Django (MVT architecture) |
| Database | SQLite (Django ORM) |
| Frontend | Django templates, HTML, CSS, JavaScript |
| Media handling | Pillow (avatars), Django FileField (attachments) |
| Version control | Git, GitHub |

## Database Design

| Model | Purpose |
|-------|---------|
| `User` | Custom user (extends `AbstractUser`) with avatar, gender and contact |
| `Email` | Subject, body, status, sender, parent email and thread root for replies |
| `Recipient` | Links an email to a user as To, CC or BCC, and tracks read state |
| `Attachment` | Files attached to an email, with size validation |
| `Label` | User-owned labels applied to emails |

## Screenshots

| Login | Create Account |
|-------|----------------|
| ![Login](Login.png) | ![Create Account](Create%20Account.png) |

| Inbox | Compose |
|-------|---------|
| ![Inbox](Inbox.png) | ![Compose](compose.png) |

| Manage Account |
|----------------|
| ![Manage Account](Manage%20Account.png) |

## Project Structure

```
DheeMail/
├── dheemail/          # Project settings and root URLs
├── mailapp/           # Main app
│   ├── models.py      # User, Email, Recipient, Attachment, Label
│   ├── views.py       # Mailbox, compose, reply/forward, labels, search
│   ├── forms.py       # Signup, compose, label and account forms
│   └── urls.py        # App routes
├── templates/         # HTML templates
├── static/mailapp/    # CSS, JavaScript and images
├── manage.py
└── requirements.txt
```

## Getting Started

### Prerequisites
- Python 3.11 or newer
- Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Priyankaachary098/DheeMail.git
cd DheeMail

# 2. Create and activate a virtual environment
python -m venv .venv

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up the database
python manage.py makemigrations mailapp
python manage.py migrate

# 5. (Optional) Create an admin user
python manage.py createsuperuser

# 6. Run the development server
python manage.py runserver
```

Open **http://127.0.0.1:8000/** in your browser.

### Try it out
1. Sign up two users (for example `alice` and `bob`).
2. Log in as `alice`, click **Compose**, and send a message to `bob`.
3. Log in as `bob` to see it in the inbox, then reply, star it or add a label.

## Possible Improvements
- Automated tests for views and models
- Move the secret key and debug settings to environment variables
- Real SMTP/IMAP integration for external email
- Docker setup and deployment

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Priyanka P**
[GitHub](https://github.com/Priyankaachary098) · [LinkedIn](https://linkedin.com/in/priyanka-p-a5a15930b)
