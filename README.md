# Sistema Integral de Tutorías (SIT) — Frontend

Aplicación web tipo **SPA** (Single Page Application) desarrollada con **React 19** y **Vite**, que actúa como panel de administración y consulta para un sistema académico y de tutorías. Incluye gestión de usuarios, cursos, profesores, semestres, calificaciones, tareas, ejercicios de apoyo y el instrumento **MSLQ** (Motivated Strategies for Learning Questionnaire) para el diagnóstico de estrategias de aprendizaje.

Consume una API REST externa (no incluida en este repositorio), esperada en `http://127.0.0.1:8000/api/`.

---

## Tabla de contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Scripts disponibles](#scripts-disponibles)
- [Variables de configuración](#variables-de-configuración)
- [Roles y navegación](#roles-y-navegación)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

---

## Características

- 🔐 Autenticación mediante **JWT** (access + refresh token) con renovación automática de sesión.
- 👥 Dos roles diferenciados: **administrador** y **estudiante**, cada uno con su propia navegación.
- 🗂️ **24 módulos CRUD** administrativos (usuarios, cursos, profesores, semestres, cortes académicos, MSLQ, tutorías, tareas, etc.).
- 📊 Componente de tabla genérico y reutilizable (`CrudTable`) con búsqueda, orden por columna, filtro por rango de fechas y exportación a Excel.
- 🔔 Notificaciones emergentes (`react-hot-toast`) para retroalimentación de operaciones.
- 📱 Interfaz responsiva con barra lateral colapsable.

## Tecnologías

| Categoría | Paquete | Versión |
|---|---|---|
| Framework UI | React / React DOM | ^19.1.1 |
| Bundler | Vite | ^7.1.2 |
| Enrutamiento | React Router DOM | ^7.9.2 |
| Peticiones HTTP | Axios | ^1.12.2 |
| Estilos | Tailwind CSS | ^4.1.13 |
| Componentes UI | Flowbite / Flowbite React / FlyonUI / Headless UI | — |
| Tablas | @tanstack/react-table | ^8.21.3 |
| Animaciones | Framer Motion | ^12.23.22 |
| Notificaciones | react-hot-toast | ^2.6.0 |
| Exportación | xlsx / file-saver | ^0.18.5 / ^2.0.5 |
| Iconografía | lucide-react | — |
| Calidad de código | ESLint 9 | ^9.33.0 |

## Estructura del proyecto

```
src/
├── admin/          # Vistas y rutas del rol administrador
├── assets/         # Recursos estáticos (imágenes)
├── components/
│   ├── auth/        # Formularios de login y registro
│   ├── crud/         # Componentes genéricos: CrudTable, CrudModal, ConfirmModal
│   ├── dashboard/     # Indicadores del rol estudiante
│   ├── estudiantes/    # Tareas, cursos, calificaciones, tutorías
│   ├── inputs/          # Controles de formulario (FloatingInput)
│   └── Registros/        # 24 tablas/formularios CRUD, una por entidad
├── context/         # AuthContext y NotificacionesContext (React Context API)
├── hooks/           # 26 hooks personalizados de acceso a la API REST
├── pages/           # AuthPanel, Layaout, Registros
├── routes/          # PrivateRoute (protección de rutas autenticadas)
├── utils/           # Configuración de Axios y generadores de ID
├── App.jsx          # Definición de rutas principales
└── main.jsx         # Punto de entrada; monta los proveedores de contexto
```

## Requisitos previos

- **Node.js** ≥ 18
- **npm** (incluido con Node.js) o **yarn**
- **Git**
- Un backend compatible corriendo en `http://127.0.0.1:8000/`, que exponga los endpoints REST bajo `/api/auth/` y `/api/academics/`.

## Instalación

```bash
# 1. Clonar el repositorio
git clone <URL-del-repositorio>
cd rrontend-react-sit

# 2. Instalar dependencias
npm install

# 3. Ejecutar en modo desarrollo
npm run dev
```

La aplicación quedará disponible en `http://localhost:5173` (puerto por defecto de Vite). El backend debe estar activo en el puerto `8000` para que el login y las consultas de datos funcionen.

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo con recarga en caliente (HMR). |
| `npm run build` | Genera la compilación de producción en `dist/`. |
| `npm run preview` | Sirve localmente la compilación de producción para verificación previa al despliegue. |
| `npm run lint` | Ejecuta ESLint sobre el código fuente. |

## Variables de configuración

> ⚠️ Actualmente las URL de la API están **codificadas de forma literal** dentro de cada hook (por ejemplo, `http://127.0.0.1:8000/api/academics/courses/`). Se recomienda migrarlas a variables de entorno gestionadas por Vite:

```bash
# .env
VITE_API_BASE_URL=http://127.0.0.1:8000/api
```

```js
// uso recomendado en los hooks
const API_URL = `${import.meta.env.VITE_API_BASE_URL}/academics/courses/`;
```

## Roles y navegación

**Estudiante:** Dashboard · Tareas · Tutorías · Calificaciones · Cursos · Ejercicios de apoyo

**Administrador:** Dashboard · Usuarios · Cursos · Profesores · Semestres · Estudiantes · Cortes académicos · Notas por corte · Tipos de clasificación · Estudiantes/Docentes por curso · Tipos de corte · Encabezados/Ítems/Respuestas MSLQ · Tareas y calificaciones · Grupos, participación y temas de tutoría

## Limitaciones conocidas

- No hay pruebas automatizadas (unitarias, integración o E2E) configuradas en el proyecto.
- El panel `DashboardAdmin.jsx` muestra actualmente valores estáticos de ejemplo en lugar de datos reales de la API.
- Las URL base de la API no están centralizadas en variables de entorno (ver sección anterior).
- El historial de Git no refleja aún un flujo de commits/ramas formal.

## Contribuir

1. Crea una rama a partir de `main`: `git checkout -b feature/nombre-de-la-funcionalidad`
2. Sigue la convención de [Commits Convencionales](https://www.conventionalcommits.org/es/v1.0.0/) (`feat:`, `fix:`, `docs:`, `refactor:`, etc.).
3. Ejecuta `npm run lint` antes de subir cambios.
4. Abre un Pull Request describiendo el cambio.

## Licencia

Proyecto de uso académico. Ajusta esta sección según la licencia real que desees aplicar (por ejemplo, MIT).
