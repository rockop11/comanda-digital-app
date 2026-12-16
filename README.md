<div align="center">

# 🍽️ Comanda Digital

**Menú digital con código QR para restaurantes, bares y cafeterías.**

Cada local gestiona su carta desde un panel propio y sus clientes la ven escaneando un QR, sin apps ni cartas impresas.

[**🚀 Ver demo en vivo**](https://comanda-digital-app.vercel.app/restaurant/cafe-fake)

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)

</div>

---

## 📖 Sobre el proyecto

**Comanda Digital** es una plataforma pensada para que los restaurantes muestren su menú de forma moderna: el cliente escanea un QR y accede a la carta actualizada desde su celular. El dueño del local puede modificar platos, categorías, precios y datos del WiFi en cualquier momento, sin reimprimir nada.

## ✨ Funcionalidades

### Para el cliente final
- 📱 Menú público accesible desde `/restaurant/[slug]` (ideal para el QR de cada mesa).
- 🗂️ Platos organizados por categorías.
- 🥗 Etiquetas dietéticas: vegano, vegetariano, sin gluten, sin lácteos y picante.
- 📶 Datos del WiFi del local a la vista.

### Para el administrador del restaurante (`RESTAURANT_ADMIN`)
- ➕ Crear, editar y eliminar **categorías** y **platos** (con imagen).
- 🔁 Activar / desactivar platos sin borrarlos.
- 🖼️ Editar nombre e imagen del restaurante.
- 📶 Editar nombre y contraseña del WiFi.
- 🔑 Cambiar su contraseña.

### Para el superadministrador (`SUPERADMIN`)
- 🏪 Dar de alta nuevos restaurantes junto con su usuario administrador.
- 🔌 Activar / desactivar restaurantes.

### Otros
- 🌐 Landing page comercial con formulario de contacto (EmailJS).
- 🔒 Rutas protegidas por rol mediante middleware.
- 🐞 Monitoreo de errores con Sentry.

## 🛠️ Tecnologías

| Área | Tecnología |
|---|---|
| **Framework** | [Next.js 14](https://nextjs.org/) (App Router) + [React 18](https://react.dev/) |
| **Lenguaje** | [TypeScript](https://www.typescriptlang.org/) |
| **Estilos** | [Tailwind CSS 4](https://tailwindcss.com/), [shadcn/ui](https://ui.shadcn.com/), [Radix UI](https://www.radix-ui.com/), [Lucide](https://lucide.dev/), `class-variance-authority`, `tailwind-merge` |
| **Base de datos** | [PostgreSQL](https://www.postgresql.org/) |
| **ORM** | [Prisma 7](https://www.prisma.io/) con `@prisma/adapter-pg` |
| **Autenticación** | [NextAuth.js](https://next-auth.js.org/) v4 + `@auth/prisma-adapter`, contraseñas con `bcryptjs` |
| **Mutaciones** | [Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations) |
| **Almacenamiento de imágenes** | [Vercel Blob](https://vercel.com/docs/storage/vercel-blob) |
| **Emails** | [EmailJS](https://www.emailjs.com/) |
| **Monitoreo** | [Sentry](https://sentry.io/) |
| **Notificaciones UI** | `react-hot-toast` |
| **Linting** | ESLint |
| **Deploy** | [Vercel](https://vercel.com/) |

## 🧱 Arquitectura

Las mutaciones (crear, editar, borrar) se hacen con **Server Actions** en lugar de API Routes, lo que evita crear endpoints a mano y mantiene el tipado de punta a punta. La lectura de datos se hace en Server Components.

```
src/
├── actions/          # Server Actions, separadas por rol
│   ├── admin/        #   acciones del superadmin
│   └── restaurant/   #   acciones del admin de restaurante
├── app/              # Rutas (App Router)
│   ├── (admin)/      #   panel de superadmin
│   ├── api/auth/     #   NextAuth
│   ├── dashboard/    #   panel del restaurante
│   ├── login/
│   └── restaurant/[slug]/   # menú público (el que abre el QR)
├── components/
│   ├── Dashboard/    # formularios, modales y vistas del panel
│   ├── LandingPage/  # secciones de la landing
│   └── ui/           # componentes base (shadcn/ui)
├── lib/              # auth, cliente de Prisma, seed, utilidades
├── services/         # consultas y envío de emails
├── types/
└── middleware.ts     # protección de rutas por rol
prisma/
├── schema.prisma
└── migrations/
```

### Modelo de datos

```
Restaurant 1 ──< MenuCategory 1 ──< Dish
    │
    └──< User (role: SUPERADMIN | RESTAURANT_ADMIN)
```

Al eliminar un restaurante o una categoría se eliminan en cascada sus categorías y platos.

## 🚀 Puesta en marcha

### Requisitos
- Node.js 20 o superior
- Una base de datos PostgreSQL
- Cuenta en Vercel (Blob), EmailJS y Sentry (opcional) si querés usar esas funciones

### Instalación

```bash
# 1. Clonar el repositorio
git clone git@github.com:rockop11/comanda-digital-app.git
cd comanda-digital-app

# 2. Instalar dependencias
npm install

# 3. Configurar las variables de entorno
# crear el archivo .env en la raíz (ver variables más abajo)

# 4. Generar el cliente de Prisma y aplicar las migraciones
npx prisma generate
npx prisma migrate dev

# 5. (Opcional) Cargar datos de prueba
npx prisma db seed

# 6. Levantar el servidor de desarrollo
npm run dev
```

La app queda disponible en [http://localhost:3000](http://localhost:3000).

### Variables de entorno

Creá un archivo `.env` en la raíz con estas variables:

| Variable | Descripción |
|---|---|
| `DATABASE_URL` | Cadena de conexión a PostgreSQL |
| `NEXTAUTH_SECRET` | Secreto para firmar las sesiones de NextAuth |
| `BLOB_READ_WRITE_TOKEN` | Token de Vercel Blob para subir imágenes |
| `NEXT_PUBLIC_SENTRY_DSN` | DSN de Sentry |
| `SENTRY_AUTH_TOKEN` | Token de Sentry para subir source maps en el build |
| `NEXT_PUBLIC_EMAILJS_SERVICE_ID` | Service ID de EmailJS |
| `NEXT_PUBLIC_EMAILJS_TEMPLATE_ID` | Template ID de EmailJS |
| `NEXT_PUBLIC_EMAILJS_PUBLIC_KEY` | Public key de EmailJS |
| `SEED_SUPERADMIN_EMAIL` / `SEED_SUPERADMIN_PASSWORD` | Credenciales del superadmin creado por el seed |

> ⚠️ Nunca subas el archivo `.env` al repositorio.

## 📜 Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Genera el cliente de Prisma y compila para producción |
| `npm run start` | Inicia la app compilada |
| `npm run lint` | Ejecuta ESLint |
| `npx prisma migrate dev` | Crea y aplica migraciones en desarrollo |
| `npx prisma db seed` | Ejecuta el seed (`src/lib/prisma/seed.ts`) |
| `npx prisma studio` | Explorador visual de la base de datos |

## 👤 Autor

[@rockop11](https://github.com/rockop11)

---

<div align="center">

Hecho con ❤️ para modernizar la experiencia en los restaurantes.

</div>
