# Sistem Informasi Geografis

This application, named **Sistem Informasi Geografis**, was developed as part of a Mercu Buana University assignment from our lecture.

## Monorepo Structure

This repository contains two main submodules:

- **frontend/** – Next.js 13 + Tailwind CSS web application
- **server/** – Go backend API

---

## Frontend: `frontend/`

A modern web application built with Next.js 13, React, and Tailwind CSS. It provides a user interface for exploring geographic information, blog posts, and admin dashboard features.

**Key Features:**

- Next.js 13, React 18, TypeScript
- Tailwind CSS for styling
- Map integration with Leaflet and React-Leaflet
- Blog, About, Wisata (Tourism), and Admin Dashboard pages
- Dark and Light mode support
- Modular component structure

**Development:**

```bash
cd frontend
npm install
npm run dev
```

---

## Backend: `server/`

A RESTful API server written in Go, using Gin and GORM. It provides endpoints for authentication, location data, events, and more.

**Key Features:**

- Go 1.22+
- Gin web framework
- GORM ORM for database access
- JWT authentication middleware
- Modular handler structure (auth, location, event, etc)

**Development:**

```bash
cd server
make dev
```

---

## License

This project is for educational purposes as part of a university assignment.
