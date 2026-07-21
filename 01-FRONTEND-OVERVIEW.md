# Frontend CondoAdmin - Documentación General

## 📋 Índice de Documentación

1. **[FRONTEND-OVERVIEW.md](01-FRONTEND-OVERVIEW.md)** - Este documento: Overview general del frontend
2. **[RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** - Descripción detallada de todas las rutas y navegación
3. **[ESTRUCTURA-MODULOS.md](03-ESTRUCTURA-MODULOS.md)** - Descripción de los módulos y sus componentes
4. **[SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)** - Sistema de autenticación, roles y permisos
5. **[FLUJO-NAVEGACION.md](05-FLUJO-NAVEGACION.md)** - Diagrama de flujo de navegación

---

## 🎯 Descripción General

CondoAdmin es una aplicación web de administración de condominios desarrollada con **React + TypeScript** utilizando **Vite** como build tool. La aplicación permite gestionar:

- **Expensas** y pagos de expensas de usuarios.
- **Propiedades** y tipos de propiedades gestionadas por el complejo habitacional.
- **Usuarios** y roles.
<!-- - **Servicios** y sus gastos -->
- **Recursos compartidos** y reservas de recursos.
- **Reportes** personalizados.
- **Propietarios** de propiedades.

---

## 🏗️ Arquitectura Técnica

```
Frontend (React + TypeScript)
         ↓
    Router (React Router v6)
         ↓
   Protected Routes (Sistema de Roles)
         ↓
   Components & Pages
         ↓
   API Endpoints (.NET Backend)
```

### Stack Tecnológico

- **Framework**: React 18
- **Lenguaje**: TypeScript
- **Build Tool**: Vite
- **Router**: React Router v6
- **Styling**: CSS custom
- **HTTP Client**: Fetch API
- **Autenticación**: JWT Token

---

## 📁 Estructura del Proyecto

```
CondoFE/
├── src/
│   ├── pages/              # Páginas principales
│   │   ├── LoginPage.tsx
│   │   ├── LandingPage.tsx
│   │   ├── NotFoundPage.tsx
│   │   └── AccessDeniedPage.tsx
│   ├── components/         # Componentes de contenido
│   │   ├── InicioContent.tsx
│   │   ├── ExpensasContent.tsx
│   │   ├── PagosContent.tsx
│   │   ├── PropiedadesContent.tsx
│   │   ├── UsuariosContent.tsx
│   │   ├── RolesContent.tsx
│   │   ├── ReportesContent.tsx
│   │   ├── ResourcesContent.tsx
│   │   └── ... más componentes
│   ├── hooks/              # Custom hooks
│   │   └── useUserRole.ts
│   ├── utils/              # Funciones utilitarias
│   │   ├── protectedRoute.tsx
│   │   └── reportUtils.ts
│   ├── api/                # Configuración de API
│   │   └── endpoints.ts
│   ├── i18n/               # Internacionalización
│   │   └── resources.ts
│   ├── App.tsx             # Componente raíz
│   └── main.tsx            # Punto de entrada
├── vite.config.ts          # Configuración de Vite
├── tsconfig.json           # Configuración de TypeScript
└── package.json            # Dependencias
```

---

## 🔐 Flujo de Autenticación

```
1. Usuario accede a la aplicación
   ↓
2. Si NO tiene token JWT guardado → Muestra LoginPage
   ↓
3. Usuario ingresa credenciales
   ↓
4. Backend retorna JWT Token
   ↓
5. Token se guarda en localStorage
   ↓
6. Aplicación renderiza LandingPage (Dashboard)
   ↓
7. LandingPage descodifica el token para obtener roles
   ↓
8. Sistema de protección de rutas permite/niega acceso según permisos
```

---

## 🎨 Estructura General de LandingPage

La página principal (LandingPage) contiene:

1. **Sidebar de Navegación**:
   - Menú expandible con módulos
   - Submenús para cada módulo
   - Iconos personalizados
   - Filtro por permisos de usuario

2. **Área de Contenido Principal**:
   - Router dinámico según la ruta actual
   - Componentes renderizados con protección de permisos

3. **Header**:
   - Información del usuario
   - Botón de logout

---

## 🔗 URLs Principales

| Ruta           | Descripción               | Rol Requerido |
| -------------- | ------------------------- | ------------- |
| `/`            | Dashboard/Inicio          | Cualquiera    |
| `/login`       | Página de login           | Público       |
| `/expensas`    | Gestión de expensas       | expensas      |
| `/pagos`       | Pagos de expensas         | pagos         |
| `/propiedades` | Listado de propiedades    | propiedades   |
| `/usuarios`    | Gestión de usuarios       | usuarios      |
| `/roles`       | Gestión de roles          | roles         |
| `/reportes`    | Visualización de reportes | reportes      |
| `/recursos`    | Recursos compartidos      | recursos      |
| `/reservas`    | Reservas de recursos      | reservas      |
| `*`            | Página no encontrada      | N/A           |

---

## 📦 Módulos Principales

### 1. **Expensas** (Grupo Expandible)

- Expensas: `/expensas`
- Pagos de Expensas: `/pagos`
- Categorías de Expensas: `/categorias-expensas`

### 2. **Propiedades** (Grupo Expandible)

- Propiedades: `/propiedades`
- Tipo de Propiedad: `/tipo-propiedades`

### 3. **Usuarios** (Grupo Expandible)

- Usuario (Perfil): `/usuario`
- Usuarios (Gestión): `/usuarios`
- Roles: `/roles`
- Gestión de Propietarios: `/duenos-propiedades`

### 4. **Servicios** (Grupo Expandible)

- Expensas de Servicio: `/expensas-servicio`
- Pagos de Servicio: `/pagos-servicio`
- Tipos de Servicio: `/tipos-servicio`

### 5. **Recursos** (Grupo Expandible)

- Recursos Compartidos: `/recursos`
- Reservas: `/reservas`

### 6. **Reportes** (Grupo Expandible)

- Reportes: `/reportes`

---

## 👥 Roles de Usuario

El sistema soporta los siguientes roles:

1. **admin** - Administrador del condominio
2. **super** - Super administrador
3. **director** - Director/Junta
4. **habitante** - Residente/Propietario
5. **auxiliar** - Personal auxiliar
6. **seguridad** - Personal de seguridad

Cada rol tiene acceso diferenciado a los módulos según las reglas de autorización.

---

## 🔄 Ciclo de Vida de la Aplicación

1. **Inicialización**: App.tsx carga y verifica token en localStorage
2. **Loading**: Muestra pantalla de carga mientras se valida token
3. **Autenticación**:
   - Si no hay token → Muestra LoginPage
   - Si hay token → Muestra LandingPage
4. **Renderización**: LandingPage renderiza sidebar + contenido según ruta
5. **Protección**: Cada ruta se protege según permisos del usuario

---

## 📡 Comunicación con Backend

Todos los endpoints están centralizados en `src/api/endpoints.ts`:

- Base URL: `https://localhost:7221/api` (configurable via `.env`)
- Autenticación: JWT Token en header `Authorization: Bearer <token>`
- Métodos: GET, POST, PUT, DELETE, PATCH

Categorías de endpoints:

- Auth (Login, Logout, Current User)
- Properties (Propiedades, Tipos)
- Users (Usuarios, Roles)
- Expenses (Expensas, Categorías, Pagos)
- Services (Servicios, Expensas, Pagos)
- Resources (Recursos, Reservas)
- Incidents (Incidentes, Tipos)
- Reports (Reportes)

---

## 📝 Siguientes Pasos

Para entender con detalle la navegación y rutas disponibles, consulta:

- **[RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** - Mapa completo de rutas
- **[ESTRUCTURA-MODULOS.md](03-ESTRUCTURA-MODULOS.md)** - Detalles de cada módulo
- **[SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)** - Cómo funcionan los permisos
