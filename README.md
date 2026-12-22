<picture><source media="(max-width: 999px)" srcset="screenshots/portada-movil.svg"><img src="screenshots/portada.svg" width="100%" alt="Expedientes Legales. Cada bufete entra con su propia marca y sus datos aparte. Detrás hay un solo código para casos, clientes, juzgados, documentos y pagos. Hecho con Next.js, TypeScript, Prisma, PostgreSQL y Docker. En la imagen, se entra con la marca del Bufete Polanco &amp; Asociados, se ve el panel general y se abre el formulario de expediente nuevo."></picture>

En producción. El código es privado: ver [Sobre el código fuente](#sobre-el-código-fuente).

## Qué es

Sistema de gestión de expedientes legales para abogados y bufetes. Centraliza casos, clientes, juzgados, documentos y pagos en una sola plataforma, con seguimiento del estado de cada expediente. Pensado para entregarse a múltiples clientes: la marca (nombre, subtítulo, ubicación, ícono PWA) es configurable por despliegue.

## Funcionalidades

- **Gestión de expedientes** con clientes, juzgados, documentos y seguimiento de casos.
- **Registro de pagos** asociados a cada expediente.
- **Generación de documentos / PDFs** y vista previa de archivos Word.
- **Autenticación de usuarios** y perfiles.
- **Marca configurable (white-label)** vía variables de entorno: login, manifest PWA y PDFs.
- **PWA instalable** en Windows del abogado, con backend siempre disponible en VPS.

## Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| Frontend | Next.js, React, TypeScript, Tailwind, Radix UI |
| Backend | Next.js (API routes), Prisma ORM |
| Base de datos | PostgreSQL |
| Documentos | jsPDF, jspdf-autotable, docx-preview |
| Datos / tablas | TanStack Table |
| Seguridad | NextAuth (sesiones), bcrypt |
| Infraestructura | Docker + docker-compose (app + PostgreSQL + nginx HTTPS), VPS |

## Mi rol

Diseño y desarrollo **full-stack**: modelo de datos (Prisma), backend, interfaz, generación de documentos, arquitectura white-label multi-cliente y despliegue con Docker en VPS con HTTPS.

## Retos y aprendizajes

- **Arquitectura white-label**: una sola base de código que se despliega para distintos bufetes con marca propia inyectada en build-time.
- **Despliegue auto-contenido**: `docker-compose` con migraciones automáticas al iniciar y PostgreSQL no expuesto a internet.
- **Modelo de datos relacional** para expedientes ↔ clientes ↔ juzgados ↔ documentos ↔ pagos.

## Capturas

> _Capturas reales del despliegue para un cliente, **Bufete Polanco & Asociados**, publicadas con su permiso. Los datos son de demostración: no aparece información real de casos._

| Inicio de sesión (white-label) | Dashboard |
|:---:|:---:|
| ![Login](screenshots/login.png) | ![Dashboard](screenshots/dashboard.png) |

| Nuevo expediente | Juzgados |
|:---:|:---:|
| ![Nuevo expediente](screenshots/nuevo-expediente.png) | ![Juzgados](screenshots/juzgados.png) |

---

### Sobre el código fuente

El código fuente es **privado** por tratarse de software propietario / de cliente con datos sensibles (información legal). Disponible para revisión en entrevista o con acceso de solo lectura bajo solicitud.

### Contacto

**Angelix Vásquez R.** · [GitHub](https://github.com/AngelixVrobles)
