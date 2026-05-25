# Library Management System (LM System) - Full-Stack Suite with MongoDB

Welcome to the **LM System Enterprise Suite**. This project has been restructured and upgraded into a complete full-stack web application featuring separate authentication views, role-locked student, librarian, and administrative dashboards, secure session-guard middleware, and instant commits to a cloud MongoDB Atlas database.

---

## 🏗 System Architecture & Directory Structure

The workspace has been organized into a professional backend-frontend model:

```
LM System/
├── server.js                # Core Node/Express server, Mongoose models, and REST API endpoints
├── package.json             # Backend server configuration & cloud dependencies
├── .env                     # Environmental connection variables (Port & MongoDB cloud URI)
└── frontend/                # Public client-side assets served by Express
    ├── index.html           # Standalone Authentication (Login & Signup Registration Gate)
    ├── css/
    │   └── style.css        # Shared layout, dark/light theme, and card aesthetics variables
    ├── js/
    │   ├── api.js           # Shared dynamic fetch wrapper for communicating with Express APIs
    │   ├── auth.js          # Authentication routing, manual login/signup triggers, query parsing
    │   ├── admin.js         # Admin dashboard view controls & privilege overrides
    │   ├── librarian.js     # Librarian console catalog control & manual circulation issues
    │   └── student.js       # Student portal self-serve checkouts and personal penalty logs
    ├── admin/
    │   └── dashboard.html   # Admin console frame (with inline session guard)
    ├── librarian/
    │   └── dashboard.html   # Librarian console frame (with inline session guard)
    └── student/
        └── dashboard.html   # Student self-service frame (with inline session guard)
```

---

## 🔐 Administrative & Portal Credentials Bypass

For ease of testing and immediate access, you can authenticate via three quick bypass options directly on the login page, or log in manually with the following default cloud credentials:

| Identity Role | Bypass User | Username / ID | Password | Access Capabilities |
| :--- | :--- | :--- | :--- | :--- |
| **Admin** | Dean Harrison | `admin` or `admin@lmsystem.org` | `admin123` | Full calibrations, system resets, audit ledger telemetries, role overrides, catalogs, circulation. |
| **Librarian** | Sarah Jenkins | `librarian` or `librarian@lmsystem.org` | `librarian123` | Add/edit catalog book copies, adjust counts, register students, process return receipts & manually issue checkouts. |
| **Student** | Aarav Sharma | `aarav.sharma` or `student@lmsystem.org` | `student123` | Renders personalized welcome metrics, self-serve Request Borrows, check current/historical copy custody, view penalties. |

---

## ⚡ Quick-Start Installation & Activation

To launch the full-stack system locally on your computer, ensure you have [Node.js](https://nodejs.org/) installed, and follow these easy steps:

### 1. Start the Server
Open a terminal in the project directory (`LM System/`) and start the application server:
```bash
npm start
```
*Alternatively, you can run:*
```bash
node server.js
```

### 2. Open the Application
Once the server starts, open your web browser and navigate to:
```
http://localhost:3000
```
The application will automatically connect to your cloud MongoDB instance and seed default books, users, settings, and logs if the database is currently fresh!

---

## 🛡 Session Guards & Security

To prevent unauthorized path navigation (role bypasses):
- Every dashboard page (`admin/dashboard.html`, `librarian/dashboard.html`, `student/dashboard.html`) contains a secure inline session validation script.
- If a student tries to access `admin/dashboard.html` manually by editing the URL, the guard clears their session and instantly redirects them back to the sign-in portal with a `?error=unauthorized_admin` alert!
