# Hi, I'm Muhammad Zaheeb 👋

**Software developer and BSCS student at FAST-NUCES (graduating 2028).**
My foundation is C++ and data structures. On top of that I build full-stack web apps end to end, then test, containerize and deploy them so people can actually use them. I'm not tied to one stack and pick up whatever a project needs.

- 🌐 Portfolio: **[muhammad-zaheeb.github.io](https://muhammad-zaheeb.github.io)**
- 🎓 BSCS at FAST-NUCES, Pakistan
- 📄 Co-author of a working paper on how 107 students check AI-written code ([summary](https://muhammad-zaheeb.github.io/#research), not yet submitted)
- 💼 Open to **internships, junior roles and freelance projects**
- 📫 [LinkedIn](https://www.linkedin.com/in/zaheeb-qureshi-22814b190/) · [zaheeb.qureshi@gmail.com](mailto:zaheeb.qureshi@gmail.com)

---

## 🚀 Featured Projects

### [Event Horizon](https://github.com/Muhammad-Zaheeb/event-horizon): Real-Time Black Hole Renderer

[![The accretion disk, lensed over and under the black hole](https://raw.githubusercontent.com/Muhammad-Zaheeb/event-horizon/main/docs/hero.jpg)](https://muhammad-zaheeb.github.io/event-horizon/)

A real-time black hole you can fly around, rendered with general relativity in your browser. Every pixel traces a ray of light backwards through the curved spacetime of a Schwarzschild black hole, live on the GPU with WebGL2, so the lensing, photon ring, Doppler beaming and gravitational redshift come out of the physics. The idea and direction are mine. The code was written by Claude, as the project credits.

**Stack:** WebGL2 · GLSL · JavaScript · a single `index.html` with zero dependencies

**🌐 Live demo:** [muhammad-zaheeb.github.io/event-horizon](https://muhammad-zaheeb.github.io/event-horizon/) · **Code:** [github.com/Muhammad-Zaheeb/event-horizon](https://github.com/Muhammad-Zaheeb/event-horizon)

---

### [NovaChat](https://github.com/Muhammad-Zaheeb/NovaChat): Real-Time Messaging App

[![CI](https://github.com/Muhammad-Zaheeb/NovaChat/actions/workflows/ci.yml/badge.svg)](https://github.com/Muhammad-Zaheeb/NovaChat/actions/workflows/ci.yml)

A full-featured messaging app: one-to-one and group chats delivered live over WebSockets, a friends system, photo/video/file sharing, voice messages, and production-grade auth and security. Built and deployed end to end on free-tier infrastructure.

**🌐 Live demo:** [novachat-v022.onrender.com](https://novachat-v022.onrender.com) *(free hosting: the first visit after idle takes about a minute to wake up)* · **Code:** [github.com/Muhammad-Zaheeb/NovaChat](https://github.com/Muhammad-Zaheeb/NovaChat)

- Typing indicators, read receipts, replies, editing, reactions and search inside a conversation
- Automatic reconnect and resync over a single WebSocket per tab, with optimistic sending and retry
- Email verification, rate-limited auth, cookie-based JWT sessions, and uploads checked by their real file type
- 94 backend tests run against a real PostgreSQL database on every push, with GitHub Actions
- Alembic migrations on deploy, daily database backups and documented restore steps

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

### [Portfolio](https://github.com/Muhammad-Zaheeb/muhammad-zaheeb.github.io): A Site Built Around a Black Hole
A live black hole stays on screen for the whole page and bends my name, the project screenshots and the sky behind it. It falls back to an ordinary page without WebGL2 or JavaScript, and respects reduced motion.

**Stack:** Astro · TypeScript · WebGL2 · GLSL · GitHub Actions

**Live:** [muhammad-zaheeb.github.io](https://muhammad-zaheeb.github.io) · **Code:** [github.com/Muhammad-Zaheeb/muhammad-zaheeb.github.io](https://github.com/Muhammad-Zaheeb/muhammad-zaheeb.github.io)

---

### [Linked List Text Editor](https://github.com/Muhammad-Zaheeb/linked-list-text-editor): Terminal Editor in C++
A small terminal text editor where the document is a doubly linked list of lines, and each line is a doubly linked list of characters. Move the cursor, insert text, backspace (including joining lines), split a line with Enter and save to a file.

**Stack:** C++17 · Data Structures (doubly linked lists)

**Code:** [github.com/Muhammad-Zaheeb/linked-list-text-editor](https://github.com/Muhammad-Zaheeb/linked-list-text-editor)

---

## 🧰 Tech Stack

**Languages:** C++ · Python · TypeScript · JavaScript · SQL

**Frontend:** React · Astro · Vite · Tailwind CSS · Zustand

**Backend:** FastAPI · SQLAlchemy · Alembic · JWT auth · WebSockets

**Database & Storage:** PostgreSQL · S3-compatible object storage

**Quality & DevOps:** pytest · ESLint · GitHub Actions CI · Docker · Sentry

**Deploy:** Render · Vercel · GitHub Pages · Neon · Supabase

**CS fundamentals:** Data Structures & Algorithms · OOP (C++) · Databases
