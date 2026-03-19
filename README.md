<div align="center">

# 🖥️ Control IT — Sistema de Gestión de Servicios IT

**Sistema web completo para la gestión integral de trabajos, inventario, equipos y estadísticas de una oficina IT.**

![Estado](https://img.shields.io/badge/Estado-En%20Producción-brightgreen?style=for-the-badge)
![Licencia](https://img.shields.io/badge/Licencia-Privada-red?style=for-the-badge)
![Versión](https://img.shields.io/badge/Versión-1.0.0-blue?style=for-the-badge)

</div>

---

> ⚠️ **Aviso de Derechos de Autor**
>
> Este repositorio es únicamente **informativo y de carácter demostrativo**. El código fuente del proyecto es **propiedad intelectual del cliente** y no puede ser publicado, distribuido ni reproducido sin autorización expresa. Las imágenes, descripciones y diagramas aquí presentados tienen como único fin mostrar las capacidades y funcionalidades del sistema desarrollado.

---

## 📸 Capturas del Sistema

### 🔐 Pantalla de Login

![Pantalla de inicio de sesión del sistema Control IT](controlit01.png)

> Pantalla de autenticación con diseño moderno y glassmorphism. Incluye login seguro con JWT, registro de usuarios y recuperación de contraseña.

---

### 📊 Dashboard Principal

![Dashboard principal con acciones rápidas, alertas de stock y gráfico de estado de trabajos](controlit02.png)

> Panel de control con acciones rápidas, KPI's en tiempo real (trabajos pendientes, insumos bajos, trabajos completados), alertas de stock bajo con detalle de cantidades, gráfico de dona interactivo para estado de trabajos y actividad reciente.

---

### 📈 Panel de Estadísticas

![Panel de estadísticas con filtros de fecha, totales y gráficos de barras](controlit03.png)

> Sección de estadísticas avanzadas con filtros por rango de fecha. Incluye tarjetas con totales (trabajos, equipos, stock, alertas), gráfico de barras con tooltips de trabajos realizados por día, y visualizaciones por estado y tipo de problema.

---

### 🗄️ Diagrama de Base de Datos

![Diagrama entidad-relación de la base de datos](db.png)

> Modelo relacional del sistema con las entidades principales: Trabajos, Inventario, Equipos, Sectores, Estados, Modalidades, Servicios y Pedidos de Stock. Diseñado con relaciones normalizadas para integridad de datos.

---

## 🚀 Tecnologías Utilizadas

### Frontend

| Tecnología                                                                                                                          | Uso                                                                 |
| :---------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------ |
| ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)                                 | Biblioteca principal para la construcción de la interfaz de usuario |
| ![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=flat-square&logo=vite&logoColor=white)                                     | Build tool y servidor de desarrollo ultrarrápido                    |
| ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)              | Framework CSS utility-first para diseño responsive                  |
| ![React Router](https://img.shields.io/badge/React_Router_7-CA4245?style=flat-square&logo=reactrouter&logoColor=white)              | Enrutamiento del lado del cliente (SPA)                             |
| ![Recharts](https://img.shields.io/badge/Recharts-FF6384?style=flat-square&logo=chart.js&logoColor=white)                           | Gráficos interactivos (donas, barras, líneas)                       |
| ![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)                   | Animaciones y transiciones fluidas                                  |
| ![Styled Components](https://img.shields.io/badge/Styled_Components-DB7093?style=flat-square&logo=styledcomponents&logoColor=white) | Estilos dinámicos con CSS-in-JS                                     |
| ![SweetAlert2](https://img.shields.io/badge/SweetAlert2-8C5EFF?style=flat-square)                                                   | Alertas y modales elegantes                                         |
| ![jsPDF](https://img.shields.io/badge/jsPDF-FF4500?style=flat-square)                                                               | Generación de reportes en PDF                                       |
| ![SheetJS](<https://img.shields.io/badge/SheetJS_(xlsx)-217346?style=flat-square&logo=microsoftexcel&logoColor=white>)              | Exportación de datos a Excel                                        |
| ![React Icons](https://img.shields.io/badge/React_Icons-E91E63?style=flat-square)                                                   | Iconografía consistente con múltiples packs                         |
| ![React Data Table](https://img.shields.io/badge/React_Data_Table-333333?style=flat-square)                                         | Tablas avanzadas con paginación, ordenamiento y búsqueda            |

### Backend

| Tecnología                                                                                               | Uso                                                   |
| :------------------------------------------------------------------------------------------------------- | :---------------------------------------------------- |
| ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) | Entorno de ejecución JavaScript del lado del servidor |
| ![Express](https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white) | Framework web minimalista para API RESTful            |
| ![Prisma](https://img.shields.io/badge/Prisma_ORM-2D3748?style=flat-square&logo=prisma&logoColor=white)  | ORM moderno con migraciones y type-safety             |
| ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)      | Base de datos relacional embebida                     |
| ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)     | Autenticación segura basada en tokens                 |
| ![bcrypt](https://img.shields.io/badge/bcryptjs-FF6F00?style=flat-square)                                | Hashing seguro de contraseñas                         |

### Herramientas de Desarrollo

| Tecnología                                                                                                        | Uso                                            |
| :---------------------------------------------------------------------------------------------------------------- | :--------------------------------------------- |
| ![ESLint](https://img.shields.io/badge/ESLint_9-4B32C3?style=flat-square&logo=eslint&logoColor=white)             | Análisis estático de código y linting          |
| ![Nodemon](https://img.shields.io/badge/Nodemon-76D04B?style=flat-square&logo=nodemon&logoColor=white)            | Reinicio automático del servidor en desarrollo |
| ![PostCSS](https://img.shields.io/badge/PostCSS-DD3A0A?style=flat-square&logo=postcss&logoColor=white)            | Procesamiento avanzado de CSS                  |
| ![Prisma Studio](https://img.shields.io/badge/Prisma_Studio-2D3748?style=flat-square&logo=prisma&logoColor=white) | Interfaz visual para explorar la base de datos |

---

## 🏗️ Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND (React 19 + Vite)               │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐   │
│  │ Dashboard │  │ Trabajos │  │Inventario│  │   Equipos     │   │
│  └──────────┘  └──────────┘  └──────────┘  └───────────────┘   │
│  ┌──────────┐  ┌───────────────┐  ┌─────────────────────────┐   │
│  │Estadíst. │  │Pedidos Stock  │  │  Gestión de Usuarios    │   │
│  └──────────┘  └───────────────┘  └─────────────────────────┘   │
│                                                                 │
│  Tailwind CSS · Framer Motion · Recharts · React Router DOM     │
└──────────────────────────┬──────────────────────────────────────┘
                           │ API REST (HTTP/JSON)
                           │ Authorization: Bearer <JWT>
┌──────────────────────────┴──────────────────────────────────────┐
│                     BACKEND (Node.js + Express 5)               │
│                                                                 │
│  ┌─────────┐  ┌──────────┐  ┌───────────┐  ┌───────────────┐   │
│  │  Auth   │  │  Jobs    │  │ Inventory │  │  Equipment    │   │
│  │ Routes  │  │ Routes   │  │  Routes   │  │   Routes      │   │
│  └─────────┘  └──────────┘  └───────────┘  └───────────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  ┌───────────────┐   │
│  │  Stats  │  │ Sectors  │  │   Meta    │  │ Stock Requests│   │
│  │ Routes  │  │ Routes   │  │  Routes   │  │    Routes     │   │
│  └──────────┘  └──────────┘  └───────────┘  └───────────────┘   │
│                                                                 │
│  Middleware JWT · bcrypt · CORS · Prisma ORM                    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                    ┌──────┴──────┐
                    │   SQLite    │
                    │  Database   │
                    └─────────────┘
```

---

## ⚙️ Funcionalidades del Sistema

### 🔐 Autenticación y Seguridad

- **Login seguro** con usuario y contraseña hasheada (bcrypt)
- **Registro de usuarios** con roles diferenciados (admin/user)
- **Recuperación de contraseña** integrada
- **Sesiones con JWT** — tokens con expiración de 24 horas
- **Rutas protegidas** — toda la aplicación requiere autenticación
- **Persistencia de sesión** — se mantiene el estado entre recargas

### 📋 Gestión de Trabajos

- **CRUD completo** de órdenes de trabajo
- Asignación de **tipo de servicio** (Mantenimiento, Reparación, Instalación, Consultoría)
- Asignación de **estado** (Pendiente, En Progreso, Completado, Cancelado)
- **Vinculación con equipos** — asociar trabajos a equipos registrados
- **Asignación de insumos** con descuento automático de stock
- **Validación de disponibilidad** — impide asignar insumos sin stock suficiente
- **Tipo de problema** — clasificación para análisis estadístico

### 📦 Control de Inventario

- **Alta de insumos** con nombre, descripción, categoría y stock
- **Stock mínimo configurable** por ítem
- **Descuento automático** al crear/editar trabajos
- **Restauración automática de stock** al modificar asignaciones
- **Alertas visuales** para ítems con stock bajo
- **Operaciones transaccionales** — garantizan la integridad de datos

### 🖨️ Gestión de Equipos

- Registro de equipos con **nombre, número Anydesk, tipo de computadora**
- **Tipo de conexión** (Cable / WiFi) con detalles de conexión
- Asociación a **sectores** para organización lógica
- Vinculación directa con trabajos realizados

### 🏢 Sectores

- Registro de sectores/áreas de la organización
- Asociación de **racks** y ubicaciones
- Agrupación lógica de equipos por sector

### 📊 Dashboard en Tiempo Real

- **KPI's principales**: trabajos pendientes, insumos bajos, completados
- **Gráfico de dona** con distribución de trabajos por estado
- **Alertas activas** de stock con detalle de cantidades actuales
- **Actividad reciente** — últimos trabajos con estado y fecha
- **Acciones rápidas** — acceso directo a las funciones más usadas
- **Barra lateral de navegación rápida** con iconos

### 📈 Panel de Estadísticas Avanzadas

- **Filtro por rango de fechas** (desde/hasta)
- **Tarjetas resumen**: total trabajos, equipos, stock y alertas
- **Gráfico de barras** con trabajos realizados por día (tooltips interactivos)
- **Trabajos por estado** — distribución visual
- **Tipos de problema** — análisis por categoría

### 📄 Pedidos de Stock

- Creación de **solicitudes de reposición** de insumos
- Estados de seguimiento: _Pendiente → Pedido → Recibido_
- Historial de pedidos con filtros

### 👥 Gestión de Usuarios

- **Alta de usuarios** con roles
- **Panel de administración** de cuentas

### 📥 Exportación de Datos

- **Generación de PDF** con reportes (jsPDF + autoTable)
- **Exportación a Excel** (SheetJS/xlsx)

---

## 🎨 Características de Diseño

- 🌗 **Tema claro/oscuro** (Dark Mode toggle)
- 🎭 **Glassmorphism** en login y tarjetas
- ✨ **Micro-animaciones** con Framer Motion
- 📱 **Diseño responsive** adaptado a distintos dispositivos
- 🧩 **Componentes reutilizables** con diseño modular
- 🎨 **Paleta de colores profesional** con gradientes modernos

---

## 🔄 Flujo de Datos

```
┌──────────┐      ┌───────────────┐      ┌──────────────┐
│ Usuario  │ ───► │  Frontend     │ ───► │   Backend    │
│          │      │  (React SPA)  │      │  (Express)   │
│          │ ◄─── │               │ ◄─── │              │
└──────────┘      └───────────────┘      └──────┬───────┘
                                                │
                  Crear/Editar Trabajo:         │
                  1. Validar stock disponible   │
                  2. Crear/actualizar trabajo   │
                  3. Descontar/restaurar stock  │
                  4. Respuesta al cliente       │
                                                │
                                         ┌──────┴───────┐
                                         │   SQLite DB  │
                                         │  (Prisma)    │
                                         └──────────────┘
```

---

## 📦 Entidades del Sistema

| Entidad                            | Descripción                                                                                           |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------- |
| **Job** (Trabajo)                  | Orden de trabajo con título, descripción, tipo de problema, fecha, estado, servicio y equipo asociado |
| **InventoryItem** (Insumo)         | Ítem de inventario con stock actual, stock mínimo y categoría                                         |
| **JobItem**                        | Relación muchos-a-muchos entre trabajos e insumos (con cantidad)                                      |
| **Equipment** (Equipo)             | Equipo informático con datos de conexión y Anydesk                                                    |
| **Sector**                         | Área organizacional con rack/ubicación                                                                |
| **Status** (Estado)                | Estados parametrizables para trabajos                                                                 |
| **ServiceType** (Tipo de Servicio) | Tipos de servicio configurables                                                                       |
| **StockRequest** (Pedido de Stock) | Solicitudes de reposición de insumos                                                                  |
| **User** (Usuario)                 | Cuentas con autenticación y roles                                                                     |

---

## 👤 Autor

Desarrollado por **Juan Avilés** — Desarrollador Full Stack

[![GitHub](https://img.shields.io/badge/GitHub-juanavilestech-181717?style=for-the-badge&logo=github)](https://github.com/juanavilestech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Juan%20Avilés-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/juanavilestech)

---

<div align="center">

_Este proyecto fue desarrollado como solución a medida para un cliente del sector IT._
_El código fuente es propiedad intelectual del cliente y no se encuentra disponible públicamente._

**© 2026 — Todos los derechos reservados**

</div>
