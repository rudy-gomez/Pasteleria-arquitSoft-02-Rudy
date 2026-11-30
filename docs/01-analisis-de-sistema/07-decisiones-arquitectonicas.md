# Decisiones arquitectónicas

| ID | Decisión arquitectónica | Driver relacionado | Justificación | Resultado |
|---|---|---|---|---|
| ADR-001 | Monolito modular | DA01 – Escalabilidad; DA06 – Mantenibilidad | Separar responsabilidades dentro de un backend desplegable como unidad. | Módulos de Plataforma, Acceso, Catálogo, Inventario, Ventas, Caja y Reportes. |
| ADR-002 | Clean Architecture | DA06 – Mantenibilidad | Aislar reglas y casos de uso de los detalles tecnológicos. | Dominio, Aplicación, Infraestructura y Presentación dentro de los módulos. |
| ADR-003 | PostgreSQL compartido con aislamiento por negocio | DA03 – Seguridad | Combinar `negocioId` en cada tabla y consulta, autorización por rol y sucursal, y claves únicas compuestas. | Datos separados lógicamente; un recurso de otro negocio responde 404 (probado en los 7 módulos). |
| ADR-004 | Transacciones e idempotencia | DA04 – Integridad | Confirmar venta, cobro y stock conjuntamente y evitar duplicados por reintentos. | Unidad de trabajo y control concurrente en PostgreSQL. |
| ADR-005 | Next.js, Tailwind CSS y API REST Node.js + Express con TypeScript | DA06 – Mantenibilidad | Next.js organiza las pantallas; Express expone HTTP sin imponer estructura al dominio. TypeScript permite contratos compartidos; Tailwind define la presentación visual. | Aplicación web y API REST; Prisma en los adaptadores de persistencia. |
| ADR-006 | Consultas directas optimizadas inicialmente | DA02 – Rendimiento | Evaluar índices y carga antes de introducir caché. | Índices por `negocioId`; la medición con k6 llevó a ADR-012. |
| ADR-007 | Movimientos trazables y restauración probada | DA05 – Recuperación y trazabilidad | Explicar cambios y recuperar información ante fallos. | Historial de operaciones, copias, monitoreo y pruebas de restauración. |

## Servicios seleccionados para el diseño

| ID | Decisión arquitectónica | Driver relacionado | Justificación | Resultado |
|---|---|---|---|---|
| ADR-008 | Cloudflare R2 para imágenes | DA01, DA02; RF04 | Almacenar fotos fuera de la instancia de aplicación mediante un adaptador. | Un sistema externo con credenciales en servidor y metadatos por negocio en PostgreSQL. |
| ADR-009 | Azure para interfaz, API y PostgreSQL administrado | DA01, DA05 | Static Web Apps publica la interfaz en CDN; Container Apps ejecuta la API en un contenedor sin estado que escala por réplicas; Azure Database for PostgreSQL ofrece copias automáticas y recuperación a un punto en el tiempo. | **Actualizado en Sprint 3:** desplegado en Chile Central con Container Apps para la interfaz (nginx) y la API, PostgreSQL flexible B1ms y Container Registry. Static Web Apps se descartó por ADR-010. |
| ADR-010 | Interfaz y API desplegadas por separado bajo un mismo origen | DA01, DA03 | La interfaz y la API se publican y escalan de forma independiente. Para que la cookie de sesión sea del mismo sitio sin dominio propio, nginx en `glase-web` actúa como proxy inverso de `/api`. | Dos contenedores; el navegador solo conoce `glase-web`; contrato OpenAPI como frontera. |
| ADR-011 | Aplicación web progresiva (PWA) con vista móvil propia | RC01; DA06 | El personal opera con frecuencia desde el celular; una PWA se instala sin tienda de aplicaciones y reutiliza la misma API. | Vista de escritorio y vista móvil con navegación inferior; escaneo de código de barras con la cámara cuando el producto lo tiene. |
| ADR-012 | Caché del catálogo en memoria (patrón Decorator) | DA02 – Rendimiento; AC01 | Con 2 000 usuarios el p95 era 2.8 s. La búsqueda de productos y las categorías (70 % de las consultas) cambian poco; existencias, ventas y caja no se guardan. | Caché de 30 s por réplica e invalidación por negocio; p95 de 0.12 s. Redis queda como opción si se necesita la misma caché en todas las réplicas. |
| ADR-013 | Integración y despliegue continuos con GitHub Actions | DA06 – Mantenibilidad; DA05 | Ningún cambio llega a producción sin pruebas; las migraciones se aplican con un usuario administrador y un acceso temporal a la base. | `develop` → PR → `main`; pruebas, cobertura mínima de 90 %, imágenes Docker y despliegue automático con verificación de `/health`. |
| ADR-014 | Vitest en lugar de Jest | DA06 – Mantenibilidad | API compatible con Jest (`describe`, `it`, `expect`), soporte nativo de TypeScript y ejecución más rápida. | 198 pruebas unitarias y de API sobre PostgreSQL real; cobertura de líneas de 95 %. |
| ADR-015 | Reportes como módulo de solo lectura | DA06; RF reportes | Los reportes leen ventas, mermas e inventario sin modificar otros módulos; Excel detrás de un puerto (`GeneradorExcel`). | Agregaciones en SQL por hora de Lima; exportación a Excel con ExcelJS. |
