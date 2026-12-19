<h1 align="center">📄 Resumify</h1>

<p align="center">
  <b>Build a clean, ATS-friendly resume in minutes, with a live preview and one-click PDF export.</b><br/>
  A full-stack resume builder with a template engine modelled on how Canva works.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React%2019-20232a?style=for-the-badge&logo=react&logoColor=61dafb" />
  <img src="https://img.shields.io/badge/Vite-646cff?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47a248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-d63aff?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
</p>

<p align="center">
  <img src="screenshots/resumify-home.jpg" width="90%" alt="Resumify home page" />
</p>

---

## ✍️ How it works

1. **Create an account**: sign up in seconds.
2. **Pick a template and colour**: choose from 6 designs (Azure, Onyx, Coral, Classic, Minimal, Elegant) and 8 colours.
3. **Fill in your details**: the resume updates **live** on the right as you type.
4. **Download as PDF**: export an A4 PDF in one click.

<p align="center">
  <img src="screenshots/resumify-builder.jpg" width="90%" alt="Resume builder with live preview" />
</p>

## ✨ Features

- **Live preview**: see every change instantly
- **6 templates × 8 colours**, all built to read cleanly through ATS software
- **Profile photo** on two-column templates
- **One-click PDF export** (html2canvas + jsPDF)
- **Dashboard**: your saved resumes, stats and recent activity
- **Save and edit**: resumes are stored in your account
- **Secure accounts**: JWT login and protected routes

<table>
  <tr>
    <td><img src="screenshots/resumify-templates.jpg" alt="Template gallery" /></td>
    <td><img src="screenshots/resumify-dashboard.jpg" alt="User dashboard" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Template gallery</sub></td>
    <td align="center"><sub>Dashboard</sub></td>
  </tr>
</table>

## 🏗️ Under the hood

- **Config-driven templates**: each design is a config object, not a separate page, so adding a new template doesn't need new layout code.
- **`ResumeRenderer` engine**: one renderer draws every template using CSS variables for colours and layout.
- **REST API**: Express + MongoDB with full resume CRUD, protected by JWT middleware.
- **Smooth UI**: GSAP animations on the landing page.

## 🧰 Tech stack

**Frontend:** React 19 · Vite · React Router · Axios · GSAP · jsPDF · html2canvas
**Backend:** Node.js · Express · MongoDB Atlas · JWT

## 💻 Run it locally

```bash
git clone https://github.com/suvad-x/resume-builder-frontend.git
cd resume-builder-frontend
npm install
npm run dev
```

The app talks to the API URL set in `src/api/axios.js`.

## 🛣️ Coming next

- AI resume assistant for wording and skill suggestions

---

<p align="center">
  Made by <a href="https://github.com/suvad-x"><b>Suvaid Dawar</b></a> · Full-stack developer · Cyber Security @ UET Lahore<br/>
  <sub>© 2026 Suvaid Dawar. All rights reserved.</sub>
</p>
