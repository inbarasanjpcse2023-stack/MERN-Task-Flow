# TaskFlow — MERN Task Management System

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)
![Node](https://img.shields.io/badge/Node.js-16+-339933?logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb)

A full-stack task management web application built with the MERN stack, featuring a modern glassmorphism UI, an extended Projects module with Gantt timeline and team assignment, and a complete Role-Based Access Control (RBAC) system.

---

## ✨ Features

### 🎨 UI Redesign — Glassmorphism
- Soft gradient background with ambient radial glow effects
- All cards use `backdrop-filter: blur()` for a frosted-glass look
- Unified design token system with CSS variables across all screens
- Font pairing: **Sora** (headings) + **DM Sans** (body)
- Fully consistent styling across Login, Register, Dashboard, and all module pages

### 📁 Projects Module (Extended)
- **Board View** — Kanban with 4 status columns: Pending, In Progress, Testing, Completed
- **Timeline View** — Gantt chart displaying each project's duration bar across months with a live "Today" marker
- **List View** — Sortable table with inline progress bars and team avatars
- **Team Assignment Panel** — Click any project to toggle team member assignments interactively

### 🔐 Role-Based Access Control (Extended)
- Three roles: **Admin**, **Manager**, **Employee**
- Permission matrix with toggle switches per role per module (Employees, Projects, Tasks, Timesheets, Attendance, System)
- User Roles tab for reassigning roles to individual users
- Every page respects permissions — action buttons are conditionally rendered based on the active role
- RBAC management page is restricted to Admin only

### 📦 Core Modules
| Module | Features |
|---|---|
| Dashboard | Stats overview with circular progress charts for all modules |
| Employees | Table with search/filter, status badges, edit permissions |
| Tasks | Kanban board (To-Do / In Progress / Completed), priority badges |
| Timesheets | Time log table with type classification and progress tracking |
| Attendance | Weekly log with On Time / Late / Absent status indicators |

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, React Router v6, Chakra UI, React Icons |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose ODM) |
| Styling | Custom CSS with glassmorphism design system |
| Fonts | Google Fonts — Sora, DM Sans |

---

## 🚀 Getting Started

### Prerequisites
- Node.js v16+
- npm v8+
- MongoDB (local or Atlas)

### 1. Clone the repository
```bash
git clone https://github.com/inbarasanjpcse2023-stack/taskflow.git
cd taskflow
```

### 2. Set up the Backend
```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory:
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5000
```

Start the server:
```bash
node app.js
```

### 3. Set up the Frontend
```bash
cd frontend
npm install
npm start
```

The app will open at `http://localhost:3000`.

### 4. Demo Role Switching
To preview different role views without a backend, use these email patterns on the login screen:

| Email contains | Role assigned |
|---|---|
| `manager` | Manager |
| `employee` | Employee |
| anything else | Admin |

---

## 📁 Project Structure

```
taskflow/
├── backend/
│   ├── config/          # Database connection
│   ├── middleware/       # Auth middleware
│   ├── models/           # Mongoose schemas
│   ├── routes/           # Express API routes
│   └── app.js
└── frontend/
    └── src/
        ├── assets/        # Images and icons
        ├── components/
        │   ├── navbar/    # Top navigation bar
        │   └── sidenav/   # Sidebar navigation
        ├── context/
        │   └── RoleContext.jsx   # RBAC context & permissions
        ├── layouts/
        │   ├── auth/      # Login & Register
        │   ├── dashboard/ # Dashboard overview
        │   ├── employees/ # Employee management
        │   ├── projects/  # Projects + Gantt + Team assign
        │   ├── tasks/     # Task kanban board
        │   ├── timesheets/# Time logging
        │   ├── attendance/# Attendance tracker
        │   └── rbac/      # Role & permission management
        └── styles/
            └── shared.css # Global design tokens & utilities
```

---

## 🔑 RBAC Permission Matrix

| Permission | Admin | Manager | Employee |
|---|:---:|:---:|:---:|
| View Employees | ✅ | ✅ | ❌ |
| Add / Delete Employee | ✅ | ❌ | ❌ |
| Add / Edit Project | ✅ | ✅ | ❌ |
| Delete Project | ✅ | ❌ | ❌ |
| Add Task | ✅ | ✅ | ❌ |
| Log Timesheet | ✅ | ✅ | ✅ |
| Mark Attendance | ✅ | ✅ | ❌ |
| Manage Roles | ✅ | ❌ | ❌ |
| View Reports | ✅ | ✅ | ❌ |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a pull request

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
