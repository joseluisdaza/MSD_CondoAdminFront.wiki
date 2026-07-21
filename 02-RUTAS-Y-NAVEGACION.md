# Rutas y Navegación - CondoAdmin Frontend

## 📍 Mapa de Rutas Completo

```
/
├── / (Raíz/Dashboard)
│   └── [Acceso: Todos los roles autenticados]
│
├── /login
│   └── [Acceso: Público - Solo si NO hay token]
│
├── /usuario
│   └── [Acceso: Autenticados - Módulo: usuario]
│   └── [Descripción: Perfil personal del usuario]
│
├── EXPENSAS (Módulo Expandible)
│   ├── /expensas
│   │   └── [Acceso: Módulo: expensas]
│   │   └── [Descripción: Listado y gestión de expensas]
│   ├── /pagos
│   │   └── [Acceso: Módulo: pagos]
│   │   └── [Descripción: Registro de pagos de expensas]
│   └── /categorias-expensas
│       └── [Acceso: Módulo: categorias-expensas]
│       └── [Descripción: Gestión de categorías de expensas]
│
├── PROPIEDADES (Módulo Expandible)
│   ├── /propiedades
│   │   └── [Acceso: Módulo: propiedades]
│   │   └── [Descripción: Listado y gestión de propiedades]
│   └── /tipo-propiedades
│       └── [Acceso: Módulo: tipo-propiedades]
│       └── [Descripción: Gestión de tipos de propiedades]
│
├── USUARIOS (Módulo Expandible)
│   ├── /usuarios
│   │   └── [Acceso: Módulo: usuarios]
│   │   └── [Descripción: Gestión de usuarios del sistema]
│   ├── /roles
│   │   └── [Acceso: Módulo: roles]
│   │   └── [Descripción: Gestión de roles y permisos]
│   └── /duenos-propiedades
│       └── [Acceso: Módulo: duenos-propiedades]
│       └── [Descripción: Gestión de propietarios de propiedades]
│
├── SERVICIOS (Módulo Expandible)
│   ├── /expensas-servicio
│   │   └── [Acceso: Módulo: expensas-servicio]
│   │   └── [Descripción: Expensas relacionadas a servicios]
│   ├── /pagos-servicio
│   │   └── [Acceso: Módulo: pagos-servicio]
│   │   └── [Descripción: Registro de pagos de servicios]
│   └── /tipos-servicio
│       └── [Acceso: Módulo: tipos-servicio]
│       └── [Descripción: Gestión de tipos de servicios]
│
├── RECURSOS (Módulo Expandible)
│   ├── /recursos
│   │   └── [Acceso: Módulo: recursos]
│   │   └── [Descripción: Recursos compartidos del condominio]
│   └── /reservas
│       └── [Acceso: Módulo: reservas]
│       └── [Descripción: Reservas de recursos]
│
├── REPORTES (Módulo Expandible)
│   └── /reportes
│       └── [Acceso: Módulo: reportes]
│       └── [Descripción: Generación y visualización de reportes]
│
├── /access-denied
│   └── [Acceso: Autenticados sin permisos]
│   └── [Descripción: Página de acceso denegado]
│
└── * (Cualquier otra ruta)
    └── [Acceso: Todos]
    └── [Descripción: Redirige a /404 (Not Found)]
```

---

## 🧭 Estructura de Navegación en el Sidebar

### Menú Lateral (Sidebar)

El menú está organizado en **6 grupos expandibles**, cada uno contiene:

#### 1. **EXPENSAS**

**Icono**: Rectángulo (gasto)

- 📊 Expensas → `/expensas`
- 💰 Pagos de Expensas → `/pagos`
- 📋 Categorías de Expensas → `/categorias-expensas`

#### 2. **PROPIEDADES**

**Icono**: Casa

- 🏠 Propiedades → `/propiedades`
- 🏷️ Tipo de Propiedad → `/tipo-propiedades`

#### 3. **USUARIOS**

**Icono**: Múltiples personas

- 👤 Usuario → `/usuario`
- 👥 Usuarios → `/usuarios`
- 🔐 Roles → `/roles`
- 👨‍💼 Gestión de Propietarios → `/duenos-propiedades`

#### 4. **SERVICIOS**

**Icono**: Líneas de servicio

- 📦 Expensas de Servicio → `/expensas-servicio`
- 💳 Pagos de Servicio → `/pagos-servicio`
- 🏷️ Tipos de Servicio → `/tipos-servicio`

#### 5. **RECURSOS**

**Icono**: Círculo dentro de cuadrado

- 🏋️ Recursos Compartidos → `/recursos`
- 📅 Reservas → `/reservas`

#### 6. **REPORTES**

**Icono**: Gráfico

- 📈 Reportes → `/reportes`

---

## 🔍 Detalles de Cada Ruta

### 1. Dashboard / Inicio (`/`)

- **Componente**: `InicioContent`
- **Descripción**: Página principal después del login
- **Contenido**:
  - Información general del usuario
  - Deudas pendientes
  - Resumen de expensas
  - Links a módulos principales
- **Permisos**: Acceso a todos los usuarios autenticados

### 2. Expensas (`/expensas`)

- **Componente**: `ExpensasContent`
- **Módulo**: `expensas`
- **Descripción**: Gestión completa de expensas del condominio
- **Funcionalidades**:
  - Listar expensas
  - Crear nuevas expensas
  - Editar expensas existentes
  - Filtrar por propiedad y estado
  - Asociar a categorías

### 3. Pagos de Expensas (`/pagos`)

- **Componente**: `PagosContent`
- **Módulo**: `pagos`
- **Descripción**: Registro y seguimiento de pagos
- **Funcionalidades**:
  - Registrar pagos de expensas
  - Listar pagos de expensas realizados
  - Filtrar por estado (pagado, pendiente)
  - Ver comprobantes

### 4. Categorías de Expensas (`/categorias-expensas`)

- **Componente**: `ExpenseCategoriesContent`
- **Módulo**: `categorias-expensas`
- **Descripción**: Gestión de categorías de clasificación
- **Funcionalidades**:
  - Crear categorías
  - Editar categorías
  - Eliminar categorías
  - Asociar a expensas

### 5. Propiedades (`/propiedades`)

- **Componente**: `PropiedadesContent`
- **Módulo**: `propiedades`
- **Descripción**: Catálogo y gestión de propiedades
- **Funcionalidades**:
  - Listar todas las propiedades
  - Ver detalles de propiedades
  - Editar información
  - Asignar propietarios
  - Ver deudas pendientes

### 6. Tipo de Propiedad (`/tipo-propiedades`)

- **Componente**: `PropertyTypesContent`
- **Módulo**: `tipo-propiedades`
- **Descripción**: Gestión de tipos de propiedad
- **Funcionalidades**:
  - Crear tipos (Departamento, Parqueo, Oficina, Tienda, etc.)
  - Editar tipos
  - Eliminar tipos
  - Ver propiedades por tipo

### 7. Usuario - Perfil (`/usuario`)

- **Componente**: `UsuarioContent`
- **Módulo**: `usuario`
- **Descripción**: Perfil del usuario actual
- **Funcionalidades**:
  - Ver información personal
  - Editar perfil
  - Ver propiedades asignadas
  - Ver deudas personales

### 8. Usuarios (`/usuarios`)

- **Componente**: `UsuariosContent`
- **Módulo**: `usuarios`
- **Descripción**: Gestión de todos los usuarios del sistema
- **Funcionalidades**:
  - Listar usuarios
  - Crear nuevos usuarios
  - Editar usuarios
  - Eliminar usuarios
  - Asignar roles
  - Asignar propiedades

### 9. Roles (`/roles`)

- **Componente**: `RolesContent`
- **Módulo**: `roles`
- **Descripción**: Gestión de roles y permisos
- **Funcionalidades**:
  - Listar roles del sistema
  - Ver permisos de cada rol
  - Crear nuevos roles
  - Editar permisos
  - Asignar roles a usuarios

### 10. Gestión de Propietarios (`/duenos-propiedades`)

- **Componente**: `PropertyOwnersContent`
- **Módulo**: `duenos-propiedades`
- **Descripción**: Gestión de relaciones propiedad-propietario
- **Funcionalidades**:
  - Asociar propietarios a propiedades
  - Ver propiedades de cada propietario
  - Cambiar propietario
  - Historial de propietarios

### 11. Expensas de Servicio (`/expensas-servicio`)

- **Componente**: `ServiceExpensesContent`
- **Módulo**: `expensas-servicio`
- **Descripción**: Gastos relacionados a servicios
- **Funcionalidades**:
  - Crear gastos de servicio
  - Listar gastos
  - Vincular a tipos de servicio
  - Asignar a propiedades

### 12. Pagos de Servicio (`/pagos-servicio`)

- **Componente**: `ServicePaymentsContent`
- **Módulo**: `pagos-servicio`
- **Descripción**: Registro de pagos de servicios
- **Funcionalidades**:
  - Registrar pagos
  - Listar pagos
  - Filtrar por estado
  - Generar recibos

### 13. Tipos de Servicio (`/tipos-servicio`)

- **Componente**: `ServiceTypesContent`
- **Módulo**: `tipos-servicio`
- **Descripción**: Definición de tipos de servicios
- **Funcionalidades**:
  - Crear tipos (Agua, Luz, Gas, Mantenimiento, etc.)
  - Editar tipos
  - Ver gastos por tipo
  - Desactivar tipos

### 14. Recursos Compartidos (`/recursos`)

- **Componente**: `ResourcesContent`
- **Módulo**: `recursos`
- **Descripción**: Gestión de áreas y recursos compartidos
- **Funcionalidades**:
  - Listar recursos (piscina, cancha, salón, parrilleros, etc.)
  - Crear recursos
  - Editar detalles
  - Ver reservas actuales
  - Gestionar capacidades

### 15. Reservas (`/reservas`)

- **Componente**: `ResourceBookingsContent`
- **Módulo**: `reservas`
- **Descripción**: Sistema de reservas de recursos
- **Funcionalidades**:
  - Ver mis reservas
  - Crear nuevas reservas
  - Cancelar reservas
  - Ver disponibilidad
  - Confirmar reservas pendientes

### 16. Reportes (`/reportes`)

- **Componente**: `ReportesContent`
- **Módulo**: `reportes`
- **Descripción**: Generación y consulta de reportes
- **Funcionalidades**:
  - Listar reportes disponibles
  - Ejecutar reportes
  - Generar reportes personalizados
  - Exportar datos
  - Visualizar gráficos

---

## 🔀 Flujos de Navegación Comunes

### Flujo 1: Pago de Expensa

```
Dashboard (/)
  → Expensas (/expensas)
  → Seleccionar expensa
  → Ver deudas (/propiedades)
  → Registrar pago (/pagos)
```

### Flujo 2: Crear Usuario

```
Dashboard (/)
  → Usuarios (/usuarios)
  → Crear nuevo usuario
  → Asignar propiedades (/duenos-propiedades)
  → Asignar rol (/roles)
```

Paa mas detalle

### Flujo 3: Consultar Reporte

```
Dashboard (/)
  → Reportes (/reportes)
  → Seleccionar reporte
  → Configurar filtros
  → Exportar/Descargar
```

### Flujo 4: Reservar Recurso

```
Dashboard (/)
  → Recursos (/recursos)
  → Ver disponibilidad
  → Reservas (/reservas)
  → Crear reserva
  → Confirmar
```

---

## 🛡️ Protección de Rutas

Cada ruta está protegida por un sistema de módulos y permisos:

```typescript
// Ejemplo: Acceso a /expensas
canViewModule(userRoles, 'expensas')
  ├─ Si true  → Muestra ExpensasContent
  └─ Si false → Muestra AccessDeniedPage
```

Ver más detalles en: **[SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)**

---

## 📱 Estados de Carga

Durante la navegación, la aplicación puede mostrar diferentes estados:

1. **Cargando Aplicación**: Pantalla con "Cargando..." mientras valida token
2. **Cargando Datos**: Spinner/loader mientras se obtienen datos de la API
3. **Error**: Mensaje de error si falla la carga
4. **Vacío**: Mensaje cuando no hay datos
5. **Cargado**: Datos mostrando completamente

---

## 🔗 Links Externos (API Endpoints)

Todas las rutas hacen requests a estos endpoints:

```
Base URL: https://localhost:7221/api

Ejemplos:
GET    /api/Expenses              → Obtener expensas
POST   /api/Expenses              → Crear expensa
PUT    /api/Expenses/{id}         → Actualizar expensa
DELETE /api/Expenses/{id}         → Eliminar expensa

GET    /api/Property              → Obtener propiedades
POST   /api/Property              → Crear propiedad
GET    /api/Users                 → Obtener usuarios
POST   /api/Users                 → Crear usuario

... más endpoints disponibles en src/api/endpoints.ts
```

---

## 📋 Resumen de Rutas

| Ruta                   | Componente               | Módulo              | Estado    |
| ---------------------- | ------------------------ | ------------------- | --------- |
| `/`                    | InicioContent            | inicio              | ✅ Activo |
| `/login`               | LoginPage                | públic              | ✅ Activo |
| `/usuario`             | UsuarioContent           | usuario             | ✅ Activo |
| `/expensas`            | ExpensasContent          | expensas            | ✅ Activo |
| `/pagos`               | PagosContent             | pagos               | ✅ Activo |
| `/categorias-expensas` | ExpenseCategoriesContent | categorias-expensas | ✅ Activo |
| `/propiedades`         | PropiedadesContent       | propiedades         | ✅ Activo |
| `/tipo-propiedades`    | PropertyTypesContent     | tipo-propiedades    | ✅ Activo |
| `/usuarios`            | UsuariosContent          | usuarios            | ✅ Activo |
| `/roles`               | RolesContent             | roles               | ✅ Activo |
| `/duenos-propiedades`  | PropertyOwnersContent    | duenos-propiedades  | ✅ Activo |
| `/expensas-servicio`   | ServiceExpensesContent   | expensas-servicio   | ✅ Activo |
| `/pagos-servicio`      | ServicePaymentsContent   | pagos-servicio      | ✅ Activo |
| `/tipos-servicio`      | ServiceTypesContent      | tipos-servicio      | ✅ Activo |
| `/recursos`            | ResourcesContent         | recursos            | ✅ Activo |
| `/reservas`            | ResourceBookingsContent  | reservas            | ✅ Activo |
| `/reportes`            | ReportesContent          | reportes            | ✅ Activo |
| `/access-denied`       | AccessDeniedPage         | N/A                 | ✅ Activo |
| `*`                    | NotFoundPage             | N/A                 | ✅ Activo |
