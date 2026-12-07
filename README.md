# ALTS - AI-Powered Campus Placement Portal

A comprehensive web application designed to streamline the campus placement process for both students and HR teams. Built with the MERN stack (MongoDB, Express.js, React, Node.js), this platform offers dynamic resume building, intelligent job matching, high-end analytics, and an intuitive application tracking system.

## 🚀 Features

### For Students
- **Interactive Dashboard:** Track applied jobs, interview statuses, and saved opportunities.
- **Smart Resume Builder:** Create ATS-friendly resumes directly on the platform with built-in templates.
- **Dynamic Profiles:** Showcase projects, live demos, GitHub repositories, technical skills, and academic achievements.
- **Real-time Notifications:** Receive updates on application status changes and interview schedules.
- **Mock AI Analysis:** Get feedback on resumes to improve ATS compatibility.

### For HR / Companies
- **Applicant Tracking System (ATS):** Manage all applicants for a job posting in one centralized dashboard.
- **Recruiter Analytics Dashboard:** Live data tracking of active jobs, total applicants, and real-time hiring funnels.
- **One-Click Resume Viewing:** View student resumes inline without downloading them.
- **Quick Status Updates:** Easily shortlist, select, or reject candidates.
- **Automated Email Integration:** Automatically send congratulatory emails (via NodeMailer) directly to the student's inbox when marked as "Selected" or "Interview Scheduled".
- **Direct Messaging:** Send quick template messages to applicants directly from the dashboard.

### System-Wide
- **Premium Aesthetics:** High-end, seamless dark and light mode styling.
- **Micro-Animations:** Fluid layout transitions and tab switching powered by Framer Motion.

## 🛠️ Tech Stack

- **Frontend:** React (Vite), React Router, Context API, Lucide React, Recharts (Analytics), Framer Motion, Vanilla CSS
- **Backend:** Node.js, Express.js, JWT (Authentication), NodeMailer (Email)
- **Database:** MongoDB (Mongoose) - *(Also supports Mock Data mode for easy local development without DB)*
- **File Parsing:** `pdf-parse`, `mammoth` (for resume text extraction)

## 📦 Installation & Setup

### Prerequisites
- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** *(optional — the app automatically runs in Mock Data mode in local development if no `MONGO_URI` is set)*

1. **Clone the repository**
   ```bash
   git clone https://github.com/Chintugoud-create/PLACEMENT-PORTOL.git
   cd PLACEMENT-PORTOL
   ```

2. **Install dependencies**
   This repository uses npm workspaces (`client` and `server`), so you can install all dependencies from the project root:
   ```bash
   npm install
   ```

3. **Environment configuration (optional)**
   If you want to connect to MongoDB, customize the JWT secret, or enable email notifications, create `server/.env` from `server/.env.example`:
   ```bash
   cp server/.env.example server/.env
   ```
   Then update the values in `server/.env`:
   - `PORT` (defaults to `5000`)
   - `MONGO_URI` (e.g., `mongodb://localhost:27017/alts-placement-portal`)
   - `JWT_SECRET`
   - `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` (for NodeMailer email notifications)

   > **Note:** If you skip this step in local development, the backend automatically runs in **Mock Data mode** without requiring MongoDB.

## ▶️ How to Run the Project

### Development Mode (Recommended)
Run the backend and frontend in two separate terminals from the project root:

**Terminal 1 — Start the Backend API (`http://localhost:5000`):**
```bash
npm run dev --workspace=server
```
*(Starts Express with `nodemon`; check API health at [http://localhost:5000/api/health](http://localhost:5000/api/health).)*

**Terminal 2 — Start the Frontend (`http://localhost:3000`):**
```bash
npm run dev --workspace=client
```
*(Starts Vite on port `3000` and proxies `/api` and `/uploads` requests to `http://localhost:5000`.)*

Alternatively, you can run `npm run dev` directly inside the `server/` and `client/` directories.

### Production Build & Start
From the project root:
```bash
# Build the React frontend (outputs to client/dist)
npm run build

# Start the backend server
npm start
```
To preview the built frontend locally:
```bash
npm run preview --workspace=client
```

### Access the Application
Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🔑 Default Mock Accounts

If you run the app without MongoDB, it will automatically use mock data. You can log in with:
- **Student:** `chintu@email.com` / `password123`
- **Company/HR:** `hr@techcorp.com` / `password123`
- **Admin:** `admin@alts.edu` / `password123`

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.
