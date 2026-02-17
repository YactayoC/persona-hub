# Personal Hub 🧠📌  
Plataforma integral de gestión personal: **gastos**, **recursos (cursos/notas/archivos)** y organización general, construida con **Next.js 16** y un enfoque **modular**.

---

## ✨ Objetivo
Centralizar en una sola app:
- Registro y análisis de **gastos** (manual + carga masiva CSV).
- Gestión de **recursos** (cursos, notas en Markdown, archivos).
- Autenticación propia con **JWT (Access + Refresh)**.
- Almacenamiento seguro de archivos en **Azure Blob Storage (SAS)**.
- Persistencia en **PostgreSQL (Supabase)** mediante **Prisma**.

---

## 🧩 Módulos Principales
### ✅ Auth
- Login/Logout
- Refresh token
- Protección de rutas privadas

### 💸 Gastos
- CRUD completo
- Categorías + filtros por tiempo
- DataGrid (MUI)
- Gráficos básicos
- Importación de CSV con validación

### 📚 Recursos
- Cursos + secciones
- Notas con soporte Markdown
- Subida de archivos (PDF y otros) a Azure Blob
- SAS tokens para accesos seguros
- Búsqueda y tags
- Seguimiento de progreso

---

## 🛠 Stack Tecnológico (V2)
**Frontend**
- Next.js 16 (App Router)
- React + TypeScript
- Material UI (MUI)
- TanStack Query

**Backend**
- Next.js Route Handlers (API en `app/api`)
- JWT (Access + Refresh)
- Zod (validación)
- Prisma (ORM)

**Infraestructura**
- PostgreSQL (Supabase)
- Azure Blob Storage (contenedor privado + SAS)

**DevOps / Calidad**
- Vercel
- ESLint + Prettier
- Git

---

## 🏗 Arquitectura y estructura modular
El proyecto sigue un enfoque por **dominios** (módulos) para escalar sin caos.

### Estructura de carpetas (resumen)
```txt
src/
  app/                  # Routing (App Router) + layouts + API routes
  modules/              # Dominios: auth, expenses, resources
  components/           # UI global reutilizable (layout + ui)
  lib/                  # Infra compartida (db, auth, storage, utils)
