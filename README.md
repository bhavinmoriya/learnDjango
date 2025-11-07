---

````markdown
# 🐍 learnDjango

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.x-success.svg)](https://www.djangoproject.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/bhavinmoriya/learnDjango/ci.yml?label=CI%20build)](https://github.com/bhavinmoriya/learnDjango/actions)

> A collection of Django learning projects — from the basics to full-stack apps.  
> Each subproject explores a new Django concept: models, views, templates, authentication, and deployment.

---

## 📘 Overview

This repository documents my learning path with **Django**, the high-level Python web framework.  
Each folder represents an independent Django project demonstrating a specific concept — such as a blog app, a to-do list, or authentication.

The goal is to provide a **practical, progressive reference** for anyone starting with Django or looking for concise, real-world examples.

---

## 🧩 Features & Topics Covered

- 🔹 Django project structure and app creation  
- 🔹 Models, migrations, and ORM relationships  
- 🔹 Function-based & class-based views  
- 🔹 Templates and static files  
- 🔹 Forms and user input handling  
- 🔹 User authentication and permissions  
- 🔹 Deployment & environment setup examples  
- 🔹 (Upcoming) REST APIs with Django REST Framework  

---

## 📂 Repository Structure

```text
learnDjango/
├── project1_simple_blog/      # Basic blog app (CRUD operations)
├── project2_todo_app/         # To-Do list with forms and templates
├── project3_user_auth/        # User registration & authentication
├── project4_rest_api/         # REST API demo using Django REST Framework (planned)
└── README.md
````

Each project folder is a **self-contained Django project** with its own:

* `manage.py`
* `requirements.txt`
* local SQLite database (ignored by git)
* and a small README explaining the specific learning goals.

---

## ⚙️ Getting Started

To run any project locally:

```bash
# 1️⃣ Clone the repository
git clone https://github.com/bhavinmoriya/learnDjango.git
cd learnDjango/project1_simple_blog

# 2️⃣ Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate  # on Windows: venv\Scripts\activate

# 3️⃣ Install dependencies
pip install -r requirements.txt

# 4️⃣ Apply migrations and run the development server
python manage.py migrate
python manage.py runserver
```

Then open your browser at:
👉 [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

---

## 🚀 Example Projects

| Project               | Description                               | Key Concepts                       |
| --------------------- | ----------------------------------------- | ---------------------------------- |
| 📝 **Simple Blog**    | Basic blog app with posts and CRUD views. | Models, Templates, Forms           |
| ✅ **To-Do App**       | Manage tasks, mark complete, and delete.  | Class-Based Views, Forms           |
| 🔐 **User Auth Demo** | User login, logout, and registration.     | Django Auth System                 |
| 🌐 **REST API (WIP)** | Simple REST endpoints using DRF.          | Django REST Framework, Serializers |

---

## 🧠 Learning Goals

* Understand Django’s MVT (Model-View-Template) architecture
* Learn reusable app design
* Master Django ORM queries
* Explore authentication, sessions, and middleware
* Build deployable web apps and REST APIs

---

## 🧱 Planned Improvements

* [ ] Add REST API and token authentication examples
* [ ] Include Docker configuration for deployment
* [ ] Add unit tests and CI/CD workflow with `uv`
* [ ] Write a beginner-friendly tutorial for each project
* [ ] Integrate frontend (React/Vue) with Django backend

---

## 🪄 Development Setup (with uv)

If you’re using [`uv`](https://github.com/astral-sh/uv) for environment and package management:

```bash
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

Export dependencies (like `pip freeze`):

```bash
uv export > requirements.txt
```

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).
Feel free to use, modify, or extend the examples for your own learning.

---

## 🤝 Contributing

Contributions, suggestions, or bug reports are welcome!
Just open an [issue](https://github.com/bhavinmoriya/learnDjango/issues) or submit a pull request.

---




