# ⚡ ElecPro — Electrician Contractor Management System
### Full-Stack: Flask (Python) Backend + HTML/CSS/JS Frontend

---

## 📁 Project Structure

```
elecpro/
│
├── app.py              ← Flask app + all API routes
├── elecpro.db          ← SQLite database (auto-created on first run)
├── requirements.txt    ← Python packages needed
│
└── static/
    ├── index.html      ← Landing page
    ├── css/
    │   └── style.css   ← Minified & enhanced stylesheet
    ├── js/
    │   └── app.js      ← Frontend JS (talks to Flask API)
    └── pages/
        ├── login.html
        ├── register.html
        ├── admin-dashboard.html
        ├── elec-dashboard.html
        ├── user-dashboard.html
        ├── electricians.html
        ├── jobs.html
        ├── tasks.html
        ├── materials.html
        ├── reports.html
        └── profile.html
```

---

## 🚀 Setup & Run

### Step 1 — Install Python packages
```bash
pip install -r requirements.txt
```

### Step 2 — Run the server
```bash
python app.py
```

### Step 3 — Open in browser
```
http://localhost:5000
```

The database is created and seeded with demo data automatically on first run.

---

## 🔐 Demo Accounts

| Role        | Email                    | Password  |
|-------------|--------------------------|-----------|
| Admin       | admin@gmail.com          | admin123  |
| Electrician | electrician@gmail.com    | elec123   |
| Client/User | user1@gmail.com          | user123   |

---

## 🌐 API Endpoints

### Auth
| Method | Endpoint       | Description       |
|--------|---------------|-------------------|
| POST   | /api/register | Register new user |
| POST   | /api/login    | Login             |
| POST   | /api/logout   | Logout            |
| GET    | /api/me       | Get current user  |
| PUT    | /api/me       | Update profile    |

### Resources
| Method | Endpoint                    | Access     |
|--------|-----------------------------|------------|
| GET    | /api/electricians           | All        |
| POST   | /api/electricians           | Admin      |
| PUT    | /api/electricians/<id>      | Admin      |
| DELETE | /api/electricians/<id>      | Admin      |
| GET    | /api/jobs                   | All        |
| POST   | /api/jobs                   | Admin      |
| PUT    | /api/jobs/<id>              | Admin/Elec |
| DELETE | /api/jobs/<id>              | Admin      |
| GET    | /api/tasks                  | All        |
| POST   | /api/tasks                  | Admin      |
| PUT    | /api/tasks/<id>             | Admin/Elec |
| DELETE | /api/tasks/<id>             | Admin      |
| GET    | /api/materials              | All        |
| POST   | /api/materials              | Admin      |
| PUT    | /api/materials/<id>         | Admin      |
| DELETE | /api/materials/<id>         | Admin      |
| GET    | /api/dashboard/stats        | All        |
| GET    | /api/reports/summary        | Admin      |

---

## 🔒 Role-Based Access

| Feature              | Admin | Electrician | User |
|----------------------|-------|-------------|------|
| View Electricians    | ✅    | ✅          | ✅   |
| Add/Edit Electrician | ✅    | ❌          | ❌   |
| View All Jobs        | ✅    | Own only    | ✅   |
| Create/Delete Jobs   | ✅    | ❌          | ❌   |
| View All Tasks       | ✅    | Own only    | ❌   |
| Update Task Progress | ✅    | ✅          | ❌   |
| View Materials       | ✅    | ✅          | ✅   |
| Add/Edit Materials   | ✅    | ❌          | ❌   |
| View Reports         | ✅    | ❌          | ❌   |

---

## 🐛 Bugs Fixed (v2)

1. **index.html truncated** — CTA section was cut off mid-tag; demo credentials used CF email obfuscation. Fixed with plain text emails and proper closing tags.
2. **login.html truncated** — File was cut off at line 81, missing `<script src="../js/app.js">` and closing HTML. Fully rewritten.
3. **admin-dashboard.html** — Called `initAdminDashboard()` without first calling `loadSession()`, so role check always failed. Fixed init order.
4. **user-dashboard.html** — Used a completely different layout with custom CSS classes (`nav-brand`, `s-avatar`, `s-name`) that did not exist in `style.css`, causing broken layout. Rewritten with standard sidebar structure.
5. **register.html** — Had duplicate `submit` event listeners (one inline, one from app.js), causing double submission and conflicts. Removed inline duplicate.
6. **electricians.html** — Hardcoded admin sidebar nav; non-admin users would see wrong navigation. Rewritten with dynamic role-based sidebar.
7. **initElectricians()** — Called `requireRole('admin')` which blocked all non-admin users from viewing electricians. Per spec, all roles can view — only edit/delete is admin-only. Fixed.
8. **redirectDashboard()** — Did not detect whether the redirect was happening from root (`/`) or inside `pages/`, leading to broken redirect paths. Fixed with path detection.
9. **style.css** — Missing classes referenced by `user-dashboard.html` (`.nav-brand`, `.nav-avatar`, `.badge-dot`, `.table-wrapper`). Added. CSS also minified from 1248 → 335 lines (~73% reduction).
10. **Logout** — `logout-btn` redirected to `../index.html` inconsistently across pages. Fixed to always use relative path back to root.
