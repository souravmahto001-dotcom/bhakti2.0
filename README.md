# BhaktiConnect — Integrated Preaching & Spiritual Education Platform (Frontend Prototype)

A responsive React + Tailwind CSS prototype based on the supplied Integrated Preaching & Spiritual Education Management System requirements.

## Run locally

1. Install Node.js 18 or later.
2. Extract this ZIP.
3. Open the extracted `bhakti-connect` folder in VS Code.
4. In the terminal run:

```bash
npm install
npm run dev
```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Included in this prototype

- Institutional dashboard and sample activity indicators
- People / congregation directory with add-participant form and search
- Learning course cards and create-course form
- Programme calendar and add-programme form
- Attendance demo interaction
- Mentorship and newcomer-care view
- Community groups and seva view
- Content posts view
- Spiritual library with add-resource form
- Contribution ledger and record-contribution form
- Centre directory
- Reports and insights
- Role selector and platform settings overview
- Responsive navigation for mobile and desktop
- Local browser storage for demo records

## Important limitations

This is a **frontend demonstration**, not a production-ready institutional system. Demo records are stored in the browser's `localStorage`. There is no real login, server, MongoDB database, payment gateway, email/WhatsApp delivery, video classroom, QR attendance verification, role enforcement, or secure audit log yet.

Before real deployment, add a backend API (for example Node.js/Express), MongoDB, secure authentication, server-enforced role-based permissions, audit logging, backups, consent and safeguarding workflows, and integrations. Sensitive devotional, mentoring, child, complaint, and financial records must not be exposed through client-side-only controls.

The allocation model described in the requirements is intentionally **not automated**. Institutional finance rules and approvals must be formally confirmed before implementing calculations.
