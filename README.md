# ConSoft · Web

> 🇪🇸 Español · [🇬🇧 English](#english)

Sistema web para **Confort & Estilo**, una empresa familiar de Medellín que diseña, fabrica y repara muebles, hace tapizado y decoración de interiores. Digitaliza lo que antes se manejaba en papel: ventas, pedidos, pagos, inventario, servicios y agenda de visitas.

Proyecto desarrollado en equipo.

## Qué incluye

| Carpeta | Qué es | Tecnologías |
|---|---|---|
| `Consoft_Cliente-main/` | Aplicación web para clientes y panel de administración | Next.js, React, TypeScript, Tailwind CSS, MUI, Radix UI, Axios |
| `ConSoft_API-main/` | API REST | Node.js, Express, MongoDB (Mongoose), JWT, bcrypt, inicio de sesión con Google, Helmet, rate limiting, pruebas |

## Módulos

- **Clientes:** catálogo de productos y servicios, pedidos y agenda de visitas.
- **Administración:** usuarios, productos y categorías, compras, servicios y visitas, ventas (pedidos y pagos), mediciones y configuración.
- **Notificaciones** y **autenticación** (cuenta propia o Google).

## Cómo correrlo en local

```bash
# API
cd ConSoft_API-main
npm install
cp .env.example .env   # si existe; configura MongoDB y el secreto JWT
npm start

# Web
cd ../Consoft_Cliente-main
npm install
npm run dev
```

Más contexto del negocio y los requisitos en [`ConSoft_API-main/README.md`](ConSoft_API-main/README.md). La versión móvil está en [consoft-movil](https://github.com/samuelmora01/consoft-movil).

---

## English

Web system for **Confort & Estilo**, a family business in Medellín (Colombia) that designs, builds and repairs furniture and does upholstery and interior decoration. It replaces paper-based processes: sales, orders, payments, inventory, services and visit scheduling. Built as a team project.

- **`Consoft_Cliente-main/`**: customer web app and admin panel. Next.js, React, TypeScript, Tailwind CSS, MUI, Radix UI.
- **`ConSoft_API-main/`**: REST API. Node.js, Express, MongoDB (Mongoose), JWT, bcrypt, Google sign-in, Helmet, rate limiting, tests.

To run it locally, see the commands above. Mobile version: [consoft-movil](https://github.com/samuelmora01/consoft-movil).
