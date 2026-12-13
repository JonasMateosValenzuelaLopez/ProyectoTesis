# EntreCasas

Tu comunidad en tu bolsillo.

## Acceso

- Panel web administrativo: https://entrecasas-admin.pages.dev/login
- App de residentes para Android (APK): [enlace de descarga](https://expo.dev/accounts/entrecasas/projects/entrecasas-residentes/builds/792a4c26-92a6-437d-8d2d-f872e46315c9)
- API: https://3-148-78-103.sslip.io

## Descripción

"EntreCasas" es una plataforma SaaS integral diseñada para modernizar la administración de condominios, villas y edificios de departamentos, y fomentar la cohesión social entre sus residentes. El sistema resuelve la fragmentación de la comunicación vecinal (habitualmente dispersa en grupos informales de mensajería), la falta de transparencia en los cobros administrativos y la ineficiencia en el control de accesos y la reserva de espacios comunes.

El ecosistema articula la gestión operativa, financiera y social mediante dos interfaces principales:

1. Panel web administrativo: diseñado para el comité de administración y la conserjería, orientado a la gestión de comunidades, unidades y residentes, el cobro de gastos comunes, el control de morosidad y el monitoreo de accesos.
2. Aplicación móvil para residentes: diseñada para el uso diario de los vecinos, permite ver los comunicados del Muro Vecinal, revisar sus cobros y avisar transferencias, reservar espacios comunes, invitar visitas con código QR, votar, leer las actas, participar en el Marketplace comunitario y gestionar su perfil.

La plataforma no procesa pagos: el Tesorero o el Administrador crean los cobros y marcan manualmente quién pagó, y el residente solo puede avisar que ya transfirió.

## Tecnologías

- Frontend web: React 19, Material UI (MUI), React Router, Vite.
- Frontend móvil: React Native, Expo, Expo Router, TypeScript.
- Backend: NestJS 12 (Node.js, TypeScript), TypeORM, JWT con Passport, bcryptjs, Nodemailer, Jest.
- Base de datos: MariaDB, administrada con Laragon y HeidiSQL, o en un contenedor de Docker.
- Infraestructura y herramientas: Git y GitHub (control de versiones), Docker y Docker Compose (contenerización de la base de datos, la API, el panel web y la app móvil), Caddy (HTTPS de la API en producción), Cloudflare Pages (publicación del panel web) y EAS Build (generación del APK).

## Estructura del repositorio

```text
FASE-1/, FASE-2/, FASE-3/         Evidencias académicas de cada fase
FASE-2/Evidencias-Proyecto/Documentación/   Documentación técnica y de la metodología
FASE-2/Evidencias-Proyecto/Sistema/
├── backend/                      API NestJS
├── bd/entrecasas_db.sql          Script que crea la base de datos
├── docker-compose.yml            Sistema completo para desarrollo
├── docker-compose.prod.yml       API y base de datos en producción, con Caddy
└── frontend/
    ├── web-admin/                Panel web administrativo
    └── mobile-residentes/        Aplicación móvil para residentes
```

## Estado actual

- Backend implementado:
  - Identidad: autenticación con contraseña o código por correo, recuperación de contraseña y solicitudes de acceso.
  - Plataforma: comunidades, módulos y alta de comunidades.
  - Comunidad: unidades, residentes y cargos, Mi hogar, guía de bienvenida y contactos.
  - Finanzas: cobros, pagos, avisos, morosidad, egresos con visado, exenciones y reportes.
  - Convivencia: Muro Vecinal con comunicados, aprobación y moderación, y reservas de espacios comunes con entrega y recepción en conserjería.
  - Directiva: votaciones y encuestas con un voto por vivienda emitido por el titular, y libro de actas.
  - Marketplace: avisos, solicitudes de contacto y moderación.
  - Accesos: invitaciones QR, garita de conserjería y autorizaciones.
  - Transversal: bitácora de auditoría y un formato único de errores.
- Base de datos: esquema completo de 40 tablas y 96 llaves foráneas.
- Pruebas: 1863 pruebas unitarias con 91 % de cobertura de sentencias, y pruebas de integración, seguridad y rendimiento contra MariaDB real, todas aprobadas.
- Panel web y aplicación móvil: conectados a la API en todas sus pantallas.
- Docker: `docker compose up --build` levanta la base de datos, la API, el panel web y el servidor de Expo.
- Despliegue en la nube: la API y MariaDB corren en un servidor con Docker Compose y Caddy, el panel web está publicado en Cloudflare Pages y la app se instala en Android con un APK generado con EAS Build. El detalle está en el [Manual técnico](FASE-2/Evidencias-Proyecto/Documentación/11-manual-tecnico.md).

## Ejecución con Docker

Requiere Docker Desktop. Desde `FASE-2/Evidencias-Proyecto/Sistema`:

1. Copiar `backend/.env.example` como `backend/.env` y completar `JWT_SECRET`.
2. Copiar `frontend/mobile-residentes/.env.example` como `frontend/mobile-residentes/.env` y poner en `EXPO_PUBLIC_API_URL` la IP del equipo que alcanza el celular.
3. Copiar `.env.example` como `.env` y poner esa misma IP en `EXPO_HOST`.
4. Ejecutar `docker compose up --build`.

La API queda en http://localhost:3000, el panel en http://localhost:5173, Expo en el puerto 8081 y MariaDB en el puerto 3307 del equipo. La base se crea con `bd/entrecasas_db.sql` la primera vez; para recrearla se usa `docker compose down -v`. El detalle está en el [Manual técnico](FASE-2/Evidencias-Proyecto/Documentación/11-manual-tecnico.md).

## Ejecución local sin Docker

1. Requisitos previos.
   - Node.js 22.13 o superior (o 24.3 o superior) y npm.
   - Laragon con MariaDB 10.10 o superior. El MariaDB 10.4 de XAMPP no sirve.
   - Expo Go en el móvil.
2. Clonar el repositorio y entrar a la carpeta del sistema.
   ```bash
   git clone https://github.com/JonasMateosValenzuelaLopez/ProyectoTesis.git
   cd ProyectoTesis/FASE-2/Evidencias-Proyecto/Sistema
   ```
3. Crear la base de datos. MariaDB debe trabajar en UTC: en Laragon, abrir `my.ini` (menú MySQL → my.ini), agregar `default-time-zone='+00:00'` bajo `[mysqld]` y reiniciar MariaDB; sin esto la API no arranca. Con MariaDB encendido, abrir HeidiSQL y ejecutar `bd/entrecasas_db.sql` (Archivo → Ejecutar archivo SQL, codificación UTF-8). El script borra y recrea `entrecasas_db`.
4. Configurar y ejecutar el backend.
   ```bash
   cd backend
   npm install
   cp .env.example .env
   npm run start:dev
   ```
   Antes de ejecutar, completar `JWT_SECRET` en `.env`. La API queda en http://localhost:3000. Sin `SMTP_HOST` no se envían correos: con `NODE_ENV=development` se imprimen en la consola.
5. Ejecutar el panel web administrativo, desde `Sistema` en otra terminal.
   ```bash
   cd frontend/web-admin
   npm install
   npm run dev
   ```
   El panel queda en http://localhost:5173.
6. Ejecutar la aplicación móvil, desde `Sistema` en otra terminal, y escanear el código QR con Expo Go.
   ```bash
   cd frontend/mobile-residentes
   npm install
   cp .env.example .env
   npx expo start -c
   ```
   En `.env`, `EXPO_PUBLIC_API_URL` debe tener la IP del equipo que ejecuta la API, porque en el celular `localhost` no sirve.

### Otros comandos del backend

```bash
npm test             # pruebas unitarias
npm run test:cov     # cobertura
npm run test:e2e     # integración, seguridad y rendimiento (crea la base entrecasas_test)
npm run lint         # análisis estático
npm run build        # compilación
```

## Integrantes y roles

| Integrante       | Rol Scrum     | Área técnica                                     |
| ---------------- | ------------- | ------------------------------------------------ |
| Camila Retamal   | Scrum Master  | Desarrollo backend e implementación de la BD     |
| Jonas Valenzuela | Product Owner | Desarrollo frontend y diseño del modelo de datos |

Ambos integrantes forman además el equipo de desarrollo.

## Metodología

Se seleccionó la metodología ágil Scrum. Esta elección permite estructurar el desarrollo incremental del software en Sprints, facilitar la detección y resolución de bloqueos técnicos y asegurar la entrega continua de un Producto Mínimo Viable (PMV).

El proyecto comenzó el 22 de agosto de 2026 y se entrega el 11 de noviembre de 2026. Los Sprints se ajustaron al avance real:

| Sprint   | Período           | Alcance                                                                                                                  | Estado                                             |
| -------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| Sprint 0 | 22 ago. al 5 sep. | Definición del proyecto, objetivos, stack tecnológico, arquitectura y repositorio.                                       | Terminado                                          |
| Sprint 1 | 6 sep. al 17 oct. | Requerimientos, flujos UI/UX y diseño del modelo de datos, a ritmo reducido por la práctica profesional.                 | Terminado                                          |
| Sprint 2 | 18 al 31 oct.     | Identidad y seguridad: esquema de la base de datos, autenticación, solicitudes de acceso, bitácora y vistas web y móvil. | Terminado                                          |
| Sprint 3 | 1 al 4 nov.       | Comunidad e integración: comunidades, unidades y residentes, y conexión de las vistas con la API.                        | Terminado                                          |
| Sprint 4 | 5 al 8 nov.       | Finanzas y convivencia: cobros, morosidad, Muro Vecinal y Marketplace.                                                   | Terminado                                          |
| Sprint 5 | 9 al 11 nov.      | Reservas y accesos con código QR, Docker, despliegue y pruebas finales.                                                  | Terminado; el despliegue en la nube se completó el 17 nov. |

Los documentos de la metodología están en la carpeta `FASE-2/Evidencias-Proyecto/Documentación/`: [Product Vision](FASE-2/Evidencias-Proyecto/Documentación/01-product-vision.md), [Product Backlog](FASE-2/Evidencias-Proyecto/Documentación/02-product-backlog.md), [Sprint Backlog](FASE-2/Evidencias-Proyecto/Documentación/03-sprint-backlog.md), [Definition of Done](FASE-2/Evidencias-Proyecto/Documentación/04-definition-of-done.md) y [Retrospectivas](FASE-2/Evidencias-Proyecto/Documentación/05-retrospectivas.md).

## Documentación

Documentación técnica:

- [Arquitectura](FASE-2/Evidencias-Proyecto/Documentación/06-arquitectura.md)
- [Modelo de datos](FASE-2/Evidencias-Proyecto/Documentación/07-modelo-datos.md)
- [Diagramas UML](FASE-2/Evidencias-Proyecto/Documentación/08-diagramas-uml.md)
- [Requisitos no funcionales](FASE-2/Evidencias-Proyecto/Documentación/09-requisitos-no-funcionales.md)
- [Plan de pruebas](FASE-2/Evidencias-Proyecto/Documentación/10-plan-pruebas.md)
- [Manual técnico](FASE-2/Evidencias-Proyecto/Documentación/11-manual-tecnico.md), que incluye el despliegue y Docker
- [Innovación](FASE-2/Evidencias-Proyecto/Documentación/12-innovacion.md)

Evidencias académicas:

- [FASE-1](FASE-1): definición del proyecto, objetivos, plan de trabajo y Carta Gantt.
- [FASE-2](FASE-2): desarrollo del proyecto, avance e informe final.
- [FASE-3](FASE-3): presentación final, diario de reflexión y autoevaluación.

## Innovación

EntreCasas reúne en una sola plataforma procesos que hoy se reparten entre grupos de mensajería, planillas y avisos en papel, donde la información se pierde, los cobros son poco claros y muchos vecinos no participan. Lo que la hace diferente:

- **Se adapta al tipo de comunidad:** cada villa, condominio o edificio activa solo los módulos que necesita.
- **Une administración y convivencia:** cobros, reservas y accesos conviven con el Muro Vecinal, el Marketplace y las votaciones.
- **Una cuenta, varias comunidades:** una persona puede tener distintos cargos y viviendas en más de una comunidad.
- **Transparencia verificable:** las acciones quedan en una bitácora de auditoría y los egresos sobre un umbral requieren visado del Presidente.
- **Dos interfaces según el usuario:** un panel web para la gestión y una app móvil para el día a día.

El detalle del problema, la diferenciación y el valor agregado está en el documento de [Innovación](FASE-2/Evidencias-Proyecto/Documentación/12-innovacion.md).

## Arquitectura

![Arquitectura de EntreCasas](FASE-2/Evidencias-Proyecto/Documentación/arquitectura.png)

La solución sigue una arquitectura en capas, con un backend modular único que expone una API RESTful:

- Capa de presentación: cliente web SPA (React) y cliente móvil (React Native + Expo).
- Capa de servicios y negocio: API RESTful en NestJS que procesa la autenticación, la autorización basada en cargos (RBAC) por comunidad, el control de accesos y la emisión de cobros.
- Capa de datos: motor relacional MariaDB, encargado de garantizar la integridad transaccional (ACID) en cobros, reservas y relaciones jerárquicas de viviendas.
