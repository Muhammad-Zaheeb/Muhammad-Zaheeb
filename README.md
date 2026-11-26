# Hi, I'm Muhammad Zaheeb 👋

**Software developer and BSCS student at FAST-NUCES (graduating 2028).**
My foundation is C++ and data structures. On top of that I build full-stack web apps end to end, then test, containerize and deploy them so people can actually use them. I'm not tied to one stack and pick up whatever a project needs.

- 🎓 3rd year BSCS at FAST-NUCES, Pakistan, with consistently strong grades in C++ courses
- 🚀 Just shipped **NovaChat**, a real-time chat app with friends, group chats, media sharing and voice messages, live and deployed
- 💼 Open to **internships, junior roles and freelance projects**
- 📫 Reach me: [LinkedIn](https://www.linkedin.com/in/zaheeb-qureshi-22814b190/) · [zaheeb.qureshi@gmail.com](mailto:zaheeb.qureshi@gmail.com)

---

## 🚀 Featured Projects

### [Event Horizon](https://github.com/Muhammad-Zaheeb/event-horizon): Real-Time Black Hole Renderer

[![The accretion disk, lensed over and under the black hole](https://raw.githubusercontent.com/Muhammad-Zaheeb/event-horizon/main/docs/hero.jpg)](https://muhammad-zaheeb.github.io/event-horizon/)

A real-time black hole you can fly around, rendered with general relativity in your browser. Every pixel traces a ray of light backwards through the curved spacetime of a Schwarzschild black hole, live on the GPU with WebGL2, so the lensing, photon ring, Doppler beaming and gravitational redshift come out of the physics. The size of the black hole's shadow follows directly from the physics rather than being drawn in.

**Stack:** WebGL2 · GLSL · JavaScript · a single `index.html` with zero dependencies

**🌐 Live demo:** [muhammad-zaheeb.github.io/event-horizon](https://muhammad-zaheeb.github.io/event-horizon/) · **Code:** [github.com/Muhammad-Zaheeb/event-horizon](https://github.com/Muhammad-Zaheeb/event-horizon)

---

### [NovaChat](https://github.com/Muhammad-Zaheeb/NovaChat): Real-Time Messaging App

[![CI](https://github.com/Muhammad-Zaheeb/NovaChat/actions/workflows/ci.yml/badge.svg)](https://github.com/Muhammad-Zaheeb/NovaChat/actions/workflows/ci.yml)

A full-featured messaging app: one-to-one and group chats delivered live over WebSockets, a friends system, photo/video/file sharing, voice messages, and production-grade auth and security. Built and deployed end to end on free-tier infrastructure.

**🌐 Live demo:** [novachat-v022.onrender.com](https://novachat-v022.onrender.com) *(free hosting: the first visit after idle takes about a minute to wake up)* · **Code:** [github.com/Muhammad-Zaheeb/NovaChat](https://github.com/Muhammad-Zaheeb/NovaChat)

**Messaging**
- Real-time 1:1 and group chats over a single WebSocket per tab, with automatic reconnect and resync
- Typing indicators, read receipts ("Seen" / "Seen by N") and online presence with last seen
- Replies with quotes, editing (15-minute window), deleting and emoji reactions
- In-conversation search, unread counts and a "New messages" divider
- Optimistic sending with retry

**Media**
- Photo, video and file sharing with drag-and-drop, paste, upload progress and a full-screen viewer
- Voice messages with recording, preview and a waveform player
- Profile pictures with a crop step

**People**
- Friend requests: you can only message, or add to a group, people who accepted
- Group admins can add and remove members, and members can leave
- Search by display name or username, with mutual friends to tell people apart

**Accounts & security**
- Email verification and password reset with 6-digit codes (expiry, attempt limits, resend limits)
- Password reset signs out every existing session (token versioning)
- Per-IP and per-email rate limiting on auth endpoints
- Cookie-based JWT sessions that stay in sync across tabs
- Uploads verified by real file type, photo location data (EXIF) stripped, downloads restricted to chat members
- Security headers in production (CSP forbidding inline scripts, HSTS and more)
- Refuses to start in production with a weak secret key, insecure cookies or local file storage

**Experience**
- Light, dark and system themes; layouts for phone and desktop
- Ctrl/⌘ + K quick switcher and keyboard shortcuts
- Browser notifications with sound, and per-conversation mute

**Engineering**
- ~90 backend tests (pytest, run against a real PostgreSQL database), ESLint, and **GitHub Actions CI** on every push
- Async SQLAlchemy 2.0 with Alembic migrations that run automatically on deploy
- Dockerfile and a Render blueprint; the API and the built frontend are served from one origin
- **Daily automated database backups** to a private bucket (keeps the newest 14) with documented restore steps
- Hourly cleanup of abandoned uploads and orphaned storage objects
- Optional Sentry error tracking with personal data scrubbed
- Documented WebSocket protocol, REST API and a step-by-step free deployment guide

**Stack:** React · TypeScript · Vite · Tailwind CSS · Zustand · FastAPI · SQLAlchemy 2.0 (async) · Alembic · PostgreSQL (Neon) · WebSockets · S3-compatible storage (Supabase) · Brevo email · Docker · Render · GitHub Actions

---

### [CampusFlow](https://github.com/Muhammad-Zaheeb/campusflow-frontend): Student Productivity App
A full-stack task manager for students, with JWT auth, task priorities, due dates and overdue tracking, light and dark mode, and a mobile-friendly UI.

**Stack:** React 19 · TypeScript · Vite · Tailwind · FastAPI · SQLAlchemy · PostgreSQL (Neon) · pytest · GitHub Actions

**Live:** [App](https://campusflow-frontend-blond.vercel.app) · [API](https://campusflow-uoi7.onrender.com) · **Code:** [Frontend](https://github.com/Muhammad-Zaheeb/campusflow-frontend) · [Backend](https://github.com/Muhammad-Zaheeb/campusflow)

> The API runs on Render's free tier, so the first request after a while can take ~30–60s to wake up.

---

### [Gali Nau](https://github.com/Muhammad-Zaheeb/cafe-demo): Café Website Concept Demo
A single-page website for a **fictional** neighbourhood café (not a real business), showing the kind of site a small café would buy: an illustrated street you can poke, a menu you build an order from, a chai you mix yourself, and an order that goes out on WhatsApp.

**Stack:** Astro · Tailwind CSS · TypeScript · inline SVG illustration

**Live:** [gali-nau.vercel.app](https://gali-nau.vercel.app) · **Code:** [github.com/Muhammad-Zaheeb/cafe-demo](https://github.com/Muhammad-Zaheeb/cafe-demo)

---

### [Linked List Text Editor](https://github.com/Muhammad-Zaheeb/linked-list-text-editor): Terminal Editor in C++
A small terminal text editor where the document is a doubly linked list of lines, and each line is a doubly linked list of characters. Move the cursor, insert text, backspace (including joining lines), split a line with Enter and save to a file.

**Stack:** C++17 · Data Structures (doubly linked lists)

**Code:** [github.com/Muhammad-Zaheeb/linked-list-text-editor](https://github.com/Muhammad-Zaheeb/linked-list-text-editor)

---

## 🧰 Tech Stack

**Languages:** C++ · Python · TypeScript · JavaScript · SQL

**Frontend:** React · Vite · Tailwind CSS · Zustand

**Backend:** FastAPI · SQLAlchemy · Alembic · JWT auth · WebSockets

**Database & Storage:** PostgreSQL · S3-compatible object storage

**Quality & DevOps:** pytest · ESLint · GitHub Actions CI · Docker · Sentry

**Deploy:** Render · Vercel · Neon · Supabase

**CS fundamentals:** Data Structures & Algorithms · OOP (C++) · Databases
