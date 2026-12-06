# Interactive AI Engineering Portfolio Site

[![React](https://img.shields.io/badge/React-19-20232A?style=flat&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat&logo=vite)](https://vitejs.dev/)
[![Netlify](https://img.shields.io/badge/Netlify-Deployed-00C7B7?style=flat&logo=netlify)](https://aravind-aariv.netlify.app/)

The interactive developer portfolio site of **Vejandla Aravind Aariv**, showcasing 8 featured AI/ML, quantum computing, and full-stack engineering projects along with experience, certifications, research focus areas, and a serverless contact workflow.

---

## Core Features
- **Interactive 3D & Motion UI**: Lazy-loaded Three.js background (`prefers-reduced-motion` aware), Lenis smooth scrolling, custom trailing cursor, and Framer Motion animations.
- **Featured Projects & Case Studies**: Showcases 8 featured projects (3 flagship systems with interactive case-study modals + 5 engineered platforms) with live Netlify demos and repository links.
- **Engineering Profile & Experience**: Tracks academic background, skills across 6 categories, research areas, certifications, and experience (Aspire Leadership Programme 2026 Cohort 4 Fellow and AI Intern at XTRAGRAD).
- **Serverless Contact Function**: Netlify Function (`netlify/functions/contact.ts`) with input validation, honeypot spam protection, CRLF header sanitization, and Nodemailer SMTP delivery.

---

## Tech Stack
- **Frontend**: React 19, TypeScript, Vite 8, Three.js, Framer Motion, Lenis, Lucide React
- **Serverless Backend**: Netlify Functions (`netlify/functions/contact.ts`), Nodemailer
- **Tooling & Testing**: Oxlint (`oxlint`), Node test runner via `tsx --test`

---

## How to Run Locally

### Prerequisites
- Node.js 20+ (tested on Node.js 26) and npm

### Installation & Execution
```bash
git clone https://github.com/aravindaariv0904-collab/Aravind-Aariv.git
cd Aravind-Aariv
npm install
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your web browser.

### Environment Variables (Optional for Contact Function)
Copy `.env.example` to `.env` if testing the SMTP contact function locally (`SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `CONTACT_TO_EMAIL`, `CONTACT_FROM_EMAIL`).

### Lint, Test, and Build
```bash
npm run lint     # Run oxlint across source files
npm test         # Run Netlify contact function unit tests (tsx --test)
npm run build    # Type-check (tsc -b) and build production bundle (vite build)
npm run preview  # Preview production build locally
```

---

## Deployment
Configured for Netlify via `netlify.toml` (`npm run build`, publish `dist`, functions `netlify/functions`, `/api/contact` redirect, and strict security headers including CSP and `X-Frame-Options: DENY`). Live deployment: [https://aravind-aariv.netlify.app/](https://aravind-aariv.netlify.app/).
