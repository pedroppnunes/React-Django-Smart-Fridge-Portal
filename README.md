# iFridge: Full-Stack React & Django Smart Refrigerator Web Portal (University Project)

![Django REST](https://img.shields.io/badge/Backend-Django%20REST-092E20?style=for-the-badge&logo=django)
![React](https://img.shields.io/badge/Frontend-React%20%7C%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Database](https://img.shields.io/badge/Database-SQLite3-003B57?style=for-the-badge&logo=sqlite)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> **University Project**: Web Applications Development (DIAM) course. Capstone full-stack engineering project demonstrating decoupled single-page application (SPA) frontend architecture interfacing with an asynchronous Python REST API backend.

## 📌 Executive Summary

**iFridge** is a modern full-stack web application designed to track smart refrigerator food inventory, monitor expiration limits (`field_limits.json`), moderate community recipe sharing (`moderator_words.json`), and manage role-based user permissions (`user_roles.json`).

The architecture follows a strict separation of concerns:
- **Backend API (`ifridge/`, `idjango/`)**: Powered by **Django REST Framework (DRF)**, exposing JSON endpoints, handling JWT/session authentication, image uploads via Pillow, and persisting state in SQLite (`db.sqlite3`).
- **Frontend SPA (`ireact/`)**: Developed using **React** and bundled via **Vite**, featuring dynamic UI components, responsive layout styling, and asynchronous API data fetching.

---

## 🚀 Key Features & Full-Stack Architecture

- **Decoupled RESTful API**: REST API endpoints managing refrigerator item CRUD operations, user moderation, and inventory alerts.
- **Role-Based Access Control (RBAC)**: Fine-grained permission matrices filtering administrative controls vs. standard consumer actions.
- **Modern React UI**: Client-side state management, hot-module replacement (HMR), and fast routing.

---

## 🛠️ Repository Structure

```text
├── idjango/              # Django core settings and URL routing dispatcher
├── ifridge/              # Main Django application logic and REST serializers
├── ireact/               # React frontend source codebase (Vite)
├── manage.py             # Django CLI administrative entry point
├── db.sqlite3            # Embedded SQLite relational database
└── *.json                # Configuration rules (limits, roles, moderation)
```

---

## 📖 Documentação & Guias de Instalação (Português)

# Projeto DIAM - 2025/2026: iFridge

## 👥 Grupo 3
- Catarina Figueiredo, 122706
- Pedro Nunes, 122704
- Sebastian Rodriguez, 122667
- Tiago Candeias, 122676

## 🚀 Como Instalar e Executar o Projeto

Como o ficheiro `.gitignore` previne que pastas pesadas de bibliotecas e ambientes virtuais sejam enviadas para o GitHub, precisas de instalar as dependências localmente na tua máquina.

### 1. Frontend (iReact)
Certifica-te que tens o [Node.js](https://nodejs.org/) instalado. Abre um terminal na raiz do projeto e segue os passos:

```bash
# 1. Entrar na pasta do frontend
cd ireact

# 2. Instalar as dependências do NPM
npm install

# 3. Executar a aplicação (o Vite vai disponibilizar a app em http://localhost:5173)
npm run dev
```

### 2. Backend (iFridge / iDjango)
Certifica-te que tens o [Python](https://www.python.org/) instalado. Abre **outro terminal** na raiz do projeto:

```bash
# 1. Criar um ambiente virtual para isolar as dependências
python -m venv venv

# 2. Ativar o ambiente virtual
venv\Scripts\activate

# 3. Instalar o Django e as dependências
pip install django djangorestframework django-cors-headers Pillow

# 4. Preparar a base de dados
python manage.py migrate

# 5. Iniciar o servidor (em http://localhost:8000)
python manage.py runserver
```
