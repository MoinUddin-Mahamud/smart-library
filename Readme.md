# 📚 Smart Library Management System

> A full-stack library management platform built as a **group final project** — covering the complete lifecycle of library operations from book procurement to member self-service, with three coordinated repositories forming one system.

---

## 🧩 System Architecture

| Component | Tech | Audience | Repo |
|---|---|---|---|
| ⚙️ **REST API** | ASP.NET Core 8 Web API, EF Core, SQL Server | Backend — powers both frontends | [smart-library-api →](https://github.com/MoinUddin-Mahamud/smart-library-api) |
| 🔷 **Admin Interface** | Angular 21, TypeScript, SSR | Librarians & staff | [library-admin-angular →](https://github.com/MoinUddin-Mahamud/library-admin-angular) |
| ⚛️ **User Portal** | React 19, TypeScript, Vite, Tailwind | Library members | [library-user-react →](https://github.com/MoinUddin-Mahamud/library-user-react) |

---

## ✨ Core Features

### Catalog & Inventory
- Books, Editions, Authors, Publishers, Categories & Subcategories
- Physical copy tracking — **Floor → Section → Rack → Shelf** hierarchy with capacity enforcement

### Procurement
- Supplier management
- **Purchase Order → GRN → Shelving** — full procurement-to-shelf workflow

### Circulation
- Borrow requests with admin approval flow
- Reservation system for unavailable books
- Fine rules with auto-calculation and payment tracking

### Membership & Access
- Member registration, profiles, and configurable membership types
- **JWT authentication** with role-based and permission-based authorization (19 granular permissions)
- Permission-based UI rendering via guards & directives (Angular) and protected routes (React)

### Member Self-Service (React Portal)
- Browse catalog with search & filters, featured books carousel
- Borrowing history, reservations, fine payments
- In-app notifications
- **PDF report export** (jsPDF + html2canvas)

### Admin Operations (Angular Panel)
- Real-time dashboard & analytics
- Borrowing, payment, and member reports
- Role & permission management

---

## 🛠️ Combined Tech Stack

| Layer | Technology |
|---|---|
| Backend | ASP.NET Core 8 Web API, Entity Framework Core, Repository + Service Pattern |
| Database | SQL Server |
| Auth | JWT Bearer + ASP.NET Identity, 19 granular permissions |
| API Docs | Swagger / OpenAPI |
| Admin Frontend | Angular 21, TypeScript, SSR (Angular Universal) |
| Member Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, React Router v7 |
| Extras | jsPDF, html2canvas, Swiper.js, React Hot Toast |

---

## 💡 What This Project Demonstrates

- **Multi-frontend architecture** — one API serving two independent clients (Angular + React) with role-specific UIs
- **Granular permission system** — 19 distinct permissions enforced both server-side (API) and client-side (guards/directives)
- **End-to-end procurement workflow** — Purchase Order → Goods Received Note → Shelf placement
- **Hierarchical inventory modeling** — Floor → Section → Rack → Shelf → Physical Copy with capacity rules
- **Repository + Service pattern** in the backend for clean separation of concerns
- **Global exception middleware** for consistent API error handling
- **PDF generation client-side** for member report downloads
- **Team collaboration** — coordinated repo structure across 3 codebases with shared API contracts

---

## 👨‍💻 Author

**Moin Uddin Mahamud** — Junior Full-Stack Developer
🔗 [GitHub Profile](https://github.com/MoinUddin-Mahamud)
