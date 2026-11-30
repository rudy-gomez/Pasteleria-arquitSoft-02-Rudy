# Nivel 2 · Diagrama de contenedores

> **Proyecto:** Plataforma SaaS de pastelerías  
> **Estado:** Implementado y desplegado en Azure (Sprint 2 y 3).

## 1. Objetivo

Mostrar las aplicaciones y almacenes de datos de la plataforma.

| Aspecto | Descripción |
|---|---|
| Pregunta que responde | ¿Qué aplicaciones y almacenes forman el sistema? |
| Audiencia | Arquitectos, desarrolladores y operaciones |
| Qué es un contenedor | Aplicación o almacén de datos; no necesariamente un contenedor Docker. |
| Nivel anterior | [Nivel 1](Nivel1-DiagramadeContextodelSistema.md) |
| Siguiente nivel | [Nivel 3](Nivel3-Diagrama-de-Componentes.md) |

## 2. Diagrama

![nivel2 contenedores](../../img/nivel2-contenedores.png)

## 3. Contenedores

| Contenedor | Tecnología | Responsabilidad | Datos que maneja |
|---|---|---|---|
| **glase-web · Aplicación web (PWA)** | Next.js exportado, servido por nginx | Interfaz de escritorio y celular. nginx actúa como proxy inverso: reenvía `/api` y `/health` a la API para que el navegador vea un solo sitio. | Estado temporal de pantalla y carrito. |
| **glase-api · API Pastelerías** | Node.js 22, Express y TypeScript | Monolito modular de 7 módulos con Clean Architecture; autoriza y coordina los casos de uso; caché del catálogo en memoria (30 s). | Opera sobre la base mediante adaptadores Prisma. |
| **glase-db · Base de datos** | PostgreSQL 17 (Azure, servidor flexible) | Persistencia, transacciones, restricciones y copias automáticas de 7 días. | Negocios, usuarios, turnos, productos, lotes, movimientos, ventas, cajas y sesiones. |

Sistemas externos:

| Sistema externo | Responsabilidad | Estado |
|---|---|---|
| **UptimeRobot** | Consulta `/health` cada 5 minutos y avisa por correo si el sistema o la base dejan de responder. | En uso |
| **Cloudflare R2** | Guardar fotografías de productos fuera del contenedor. | Adaptador implementado; en el piloto las fotos se guardan en el disco de la API |

## 4. Relaciones

| Origen | Destino | Descripción | Protocolo |
|---|---|---|---|
| Usuarios | glase-web | Utilizan la interfaz desde el navegador o el celular. | HTTPS |
| glase-web | glase-api | Reenvía `/api/*` con conexiones reutilizables (*keepalive*). | HTTPS/JSON |
| glase-api | glase-db | Consulta y modifica información con el usuario limitado `glase_app`. | PostgreSQL con TLS |
| UptimeRobot | glase-web | Comprueba la disponibilidad. | HTTPS |
| glase-api | Cloudflare R2 | Guardar y recuperar fotografías (previsto). | HTTPS (API S3) |

## 5. Decisiones arquitectónicas reflejadas

| Decisión | Alternativa descartada | Motivo |
|---|---|---|
| Monolito modular | Microservicios iniciales | Mantener transacciones locales y una operación sencilla. |
| Next.js + Tailwind y Express + TypeScript | Backend duplicado en Next.js y Express | Mantener una sola API con las reglas; interfaz exportable y componentes reutilizables. |
| PostgreSQL | Base documental inicial | El modelo requiere relaciones, restricciones y transacciones. |
| Caché en memoria por réplica | Redis desde el inicio | Se midió primero; 30 s de caché bastaron para bajar el p95 de 2.8 s a 0.12 s. |
| Réplicas automáticas y base administrada | Infraestructura redundante en varias regiones | Ajustado al crédito de estudiante; la API siempre mantiene al menos una réplica. |

- **Despliegue real:** Azure Container Apps para `glase-web` (1 a 3 réplicas) y `glase-api` (1 a 5 réplicas), Azure Database for PostgreSQL y Azure Container Registry, en Chile Central.
- **Un solo origen:** se descartó Static Web Apps + API en otro dominio; con nginx como proxy la cookie de sesión es del mismo sitio (ADR-010).
- **Caché:** tras medir con k6 se agregó caché del catálogo en la API (ADR-012).
- **Entrega continua:** GitHub Actions prueba, construye y despliega en cada merge a `main` (ADR-013).
- Procedimiento completo: [despliegue.md](https://github.com/rudy-gomez/sweetly/blob/main/docs/despliegue.md).

## 6. Seguridad entre contenedores

| Comunicación | Medida |
|---|---|
| Navegador → API | HTTPS, sesión revocable, cookie HttpOnly/Secure y protección CSRF. |
| Navegador → glase-web → API | Un solo origen; solo glase-web conoce la dirección de la API. |
| API → PostgreSQL | Usuario `glase_app` sin permisos para cambiar tablas; toda consulta filtra por `negocioId`; firewall que solo admite servicios de Azure. |
| API → Archivos | Credenciales solo en servidor; validación de formato, tamaño y negocio autorizado. |

- Contraseñas: Argon2id. Secretos fuera de Git; migraciones con rol separado.
