# Flujo de Navegación - CondoAdmin Frontend

## 🗺️ Diagrama General de Navegación

```
┌──────────────────────────────────────────────────────────────────┐
│                         APLICACIÓN CONDOADMIN                    │
└──────────────────────────────────────────────────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
            ¿Token en localStorage?
           (Usuario autenticado?)
                 │         │
          SÍ     │         │     NO
                 │         │
                 ▼         ▼
            ┌─────────────────────┐
            │   App Component     │
            └──────────┬──────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
        ▼                             ▼
    ┌─────────────┐         ┌──────────────┐
    │  LoginPage  │         │  LandingPage │
    │ (/login)    │         │   (/)        │
    └─────────────┘         └──────────────┘
          │                       │
      Ingresa                  Descodifica
   credenciales               JWT Token
          │                       │
      Backend                 Obtiene
      retorna                  roles
      Token                      │
          │                   Renderiza:
    Guarda en                 ├─ Sidebar
   localStorage               ├─ Header
          │                   └─ Routes
          │
      Recarga
          │
          ▼
    ┌──────────────┐
    │  LandingPage │ ◄─────┘
    │   (/)        │
    └──────────────┘
```

---

## 🔄 Flujo Completo de Sesión

### 1️⃣ INICIO DE SESIÓN (Primer Acceso)

```
USUARIO ACCEDE A LA APP
        │
        ▼
  App.tsx CARGA
        │
        ▼
  Busca token en localStorage
        │
    ┌───┴───┐
    │       │
   NO      SÍ
    │       │
    ▼       ▼
  token  token
  = null = "eyJ..."
    │       │
    ▼       ▼
  Renderiza  setToken
  LoginPage  isLoading=false
    │       │
    │       ▼
    │   Renderiza
    │   LandingPage
    │       │
    ├───────┤
    │       │
    ▼
  Usuario ve
  LoginPage
    │
    ▼
  Ingresa usuario/contraseña
    │
    ▼
  POST /api/Auth/Login
    │
  ┌─┴─┐
  │   │
 ✅  ❌
  │   │
  ▼   ▼
Token Mostrar
obtenido error
  │
  ▼
localStorage.setItem('authToken', token)
  │
  ▼
setToken(token)
  │
  ▼
App renderiza LandingPage
  │
  ▼
LandingPage descodifica token
  │
  ▼
Obtiene roles del usuario
  │
  ▼
Renderiza sidebar + contenido
```

### 2️⃣ NAVEGACIÓN DENTRO DE LA APP

```
Usuario en Dashboard (/)
        │
        ▼
    Ve Sidebar
 (Grupos expandibles)
        │
        ▼
¿Tiene permiso para módulo?
    │         │
   NO        SÍ
    │         │
    ▼         ▼
 No muestra   Muestra
  item en     item en
  sidebar     sidebar
              │
              ▼
         Usuario hace click
              │
              ▼
         Link actualiza ruta
              │
              ▼
         useRoutes() selecciona
         componente correcto
              │
              ▼
         canViewModule()
         verifica permiso
         │          │
        NO         SÍ
         │          │
         ▼          ▼
    AccessDenied  Renderiza
      Page        componente
         │          │
         │          ▼
         │       Componente
         │       muestra datos
         │       y funcionalidades
         │
         └────────┬────────┘
                  │
                  ▼
            Usuario interactúa
         (CRUD, Filtros, etc.)
```

### 3️⃣ LOGOUT

```
Usuario hace click en Logout
        │
        ▼
¿Confirma salida?
    │       │
   NO      SÍ
    │       │
    ▼       ▼
 Cancela  POST /api/Auth/logout
          (con Authorization header)
          │
          ▼
    localStorage.removeItem('authToken')
          │
          ▼
        setToken(null)
          │
          ▼
    App renderiza LoginPage
          │
          ▼
    Usuario ven pantalla de login
```

---

## 📍 Flujos por Módulo

### 📊 MÓDULO EXPENSAS: Crear Nueva Expensa

```
Usuario en Dashboard (/)
        │
        ▼
    Sidebar → Expensas (grupo)
        │
        ▼
    Expande grupo
        │
        ▼
    Click en "Expensas" → /expensas
        │
        ▼
    ExpensasContent carga
        │
        ▼
    GET /api/Expenses
        │
        ▼
    Renderiza lista de expensas
        │
        ▼
    Usuario hace click "Crear Expensa"
        │
        ▼
    Modal/Formulario abre
    ├─ Descripción
    ├─ Monto
    ├─ Categoría (GET /api/ExpenseCategories)
    ├─ Propiedad (GET /api/Property)
    └─ Fecha
        │
        ▼
    Usuario completa datos
        │
        ▼
    Hace click "Guardar"
        │
        ▼
    POST /api/Expenses (datos)
        │
    ┌──┴──┐
    │     │
   ✅    ❌
    │     │
    ▼     ▼
  Éxito  Error
    │     │
    ▼     ▼
  Refresca Muestra
  lista    notificación
    │      de error
    ▼
  Muestra nueva
  expensa en lista
    │
    ▼
  Notificación "Creado"
```

### 💳 MÓDULO PAGOS: Registrar Pago de Expensa

```
Usuario en Dashboard (/)
        │
        ▼
    Sidebar → Expensas → Pagos
        │
        ▼
    /pagos
        │
        ▼
    PagosContent carga
        │
        ▼
    GET /api/ExpensePayments
        │
        ▼
    Renderiza lista de pagos
        │
        ▼
    Usuario hace click "Nuevo Pago"
        │
        ▼
    Formulario abre
    ├─ Propiedad (dropdown)
    ├─ Expensas relacionadas (GET)
    ├─ Monto
    ├─ Comprobante (archivo)
    └─ Fecha pago
        │
        ▼
    Usuario completa
        │
        ▼
    Hace click "Registrar"
        │
        ▼
    POST /api/ExpensePayments
        │
    ┌──┴──┐
    │     │
   ✅    ❌
    │     │
    ▼     ▼
  Éxito  Error
    │     │
    ▼     ▼
  Refresca Muestra
  lista    error
    │
    ▼
  Marca expensa
  como pagada
```

### 🏠 MÓDULO PROPIEDADES: Ver Deudas

```
Usuario en Dashboard (/)
        │
        ▼
    Sidebar → Propiedades
        │
        ▼
    Click en "Propiedades" → /propiedades
        │
        ▼
    PropiedadesContent carga
        │
        ▼
    GET /api/Property
        │
        ▼
    Renderiza lista de propiedades
    (con deudas pendientes destacadas)
        │
        ▼
    Usuario hace click en propiedad
        │
        ▼
    Modal de detalles abre
    ├─ Nombre: "Departamento 1 A Torre 2"
    ├─ Tipo: Departamento
    ├─ Propietario: "Juan Pérez"
    ├─ Deudas Pendientes: Bs 300
    └─ Último Pago: 08/08/2025
        │
        ▼
    Usuario ve detalles
        │
        ▼
    Hace click "Ver Pagos"
        │
        ▼
    Navega a /pagos (con filtro de propiedad)
        │
        ▼
    Ve lista de pagos de esa propiedad
```

### 👥 MÓDULO USUARIOS: Crear Nuevo Usuario

```
Usuario (Admin) en Dashboard
        │
        ▼
    Sidebar → Usuarios → Usuarios
        │
        ▼
    /usuarios
        │
        ▼
    UsuariosContent carga
        │
        ▼
    GET /api/Users
        │
        ▼
    Renderiza lista de usuarios
        │
        ▼
    Click "Nuevo Usuario"
        │
        ▼
    Formulario abre
    ├─ Nombre
    ├─ Apellido
    ├─ Email
    ├─ Usuario (username)
    ├─ Contraseña (generada o ingresada)
    └─ Rol (dropdown - GET /api/Role)
        │
        ▼
    Admin completa datos
        │
        ▼
    Click "Guardar"
        │
        ▼
    POST /api/Users
        │
    ┌──┴──┐
    │     │
   ✅    ❌
    │     │
    ▼     ▼
  Éxito  Error
    │     │
    ▼     ▼
  Usuario Muestra
  creado  error
    │
    ▼
  Modal abre: "Asignar Propiedades"
    │
    ▼
  GET /api/Property
    │
    ▼
  Admin selecciona propiedades
    │
    ▼
  POST /api/PropertyOwners
        │
        ▼
    Propiedades asignadas
    │
    ▼
    Notificación "Usuario creado exitosamente"
```

### 🔐 MÓDULO ROLES: Ver y Editar Permisos

```
Usuario (Super Admin) en Dashboard
        │
        ▼
    Sidebar → Usuarios → Roles
        │
        ▼
    /roles
        │
        ▼
    RolesContent carga
        │
        ▼
    GET /api/Role
        │
        ▼
    Renderiza lista de roles
    ├─ Admin
    ├─ Super
    ├─ Director
    ├─ Habitante
    ├─ Auxiliar
    └─ Seguridad
        │
        ▼
    Click en rol (ej: "Director")
        │
        ▼
    Detalles abren
        │
        ▼
    Muestra matriz de permisos
    ├─ ☑️  Expensas: Lectura
    ├─ ☑️  Expensas: Pago
    ├─ ☐  Expensas: Crear
    ├─ ☑️  Propiedades: Lectura
    └─ ... (más permisos)
        │
        ▼
    Admin modifica checkboxes
        │
        ▼
    Click "Guardar Cambios"
        │
        ▼
    PUT /api/Role/{id}
        │
    ┌──┴──┐
    │     │
   ✅    ❌
    │     │
    ▼     ▼
  Éxito  Error
    │
    ▼
  Notificación
  "Permisos actualizados"
```

### 📈 MÓDULO REPORTES: Generar Reporte

```
Usuario en Dashboard (/)
        │
        ▼
    Sidebar → Reportes
        │
        ▼
    /reportes
        │
        ▼
    ReportesContent carga
        │
        ▼
    GET /api/Reports
        │
        ▼
    Renderiza lista de reportes disponibles
    ├─ Expensas por período
    ├─ Deudas pendientes
    ├─ Análisis por categoría
    └─ ... (más reportes)
        │
        ▼
    Usuario selecciona reporte
        │
        ▼
    Formulario de filtros abre
    ├─ Período (desde-hasta)
    ├─ Propiedad (opcional)
    ├─ Categoría (opcional)
    └─ Formato (PDF/Excel/CSV)
        │
        ▼
    Usuario configura filtros
        │
        ▼
    Click "Generar"
        │
        ▼
    POST /api/Reports/{id}/Execute (con filtros)
        │
        ▼
    Backend procesa datos
        │
        ▼
    ReportViewer component carga
        │
        ▼
    Renderiza:
    ├─ Tabla de datos
    ├─ Gráficos
    └─ Botones de exportación
        │
        ▼
    Usuario puede:
    ├─ Click "Descargar PDF"
    ├─ Click "Descargar Excel"
    └─ Click "Compartir"
```

### 📅 MÓDULO RECURSOS: Reservar Recurso

```
Usuario (Habitante) en Dashboard
        │
        ▼
    Sidebar → Recursos
        │
        ▼
    /recursos
        │
        ▼
    ResourcesContent carga
        │
        ▼
    GET /api/Resources
        │
        ▼
    Renderiza recursos disponibles
    ├─ Salón de Usos Múltiples
    ├─ Cancha de Fútbol
    ├─ Piscina
    └─ Zona de Asados
        │
        ▼
    Usuario hace click "Reservar"
        │
        ▼
    Navega a /reservas
        │
        ▼
    ResourceBookingsContent carga
        │
        ▼
    Formulario abre
    ├─ Recurso (preseleccionado)
    ├─ Fecha
    ├─ Hora Inicio
    ├─ Hora Fin
    └─ Notas
        │
        ▼
    Usuario completa
        │
        ▼
    Click "Confirmar Reserva"
        │
        ▼
    POST /api/ResourceBookings
        │
    ┌──┴──┐
    │     │
   ✅    ❌
    │     │
    ▼     ▼
  Éxito  Error
    │     │
    ▼     ▼
  Reserva Mostrar
  creada  error
  (Pendiente
   confirmación)
        │
        ▼
    Admin puede confirmar
    en /reservas (admin)
```

---

## 🔀 Flujos de Cambio de Ruta

### Cambio Dentro del Mismo Módulo

```
/expensas → /pagos
    │
    ▼
React Router actualiza ruta
    │
    ▼
Componente anterior desmonta
    │
    ▼
Nuevo componente monta
    │
    ▼
canViewModule() verifica permiso
    │
    ▼
GET API para datos nuevos
    │
    ▼
Renderiza nuevo componente
```

### Cambio a Módulo Diferente (con permiso)

```
/expensas → /propiedades
    │
    ▼
React Router actualiza ruta
    │
    ▼
Sidebar se actualiza
(resalta nuevo item)
    │
    ▼
Contenido principal se actualiza
    │
    ▼
Ejecuta canViewModule()
    │
    ▼
Carga datos de propiedad
    │
    ▼
Renderiza PropiedadesContent
```

### Cambio a Módulo sin Permiso

```
Usuario intenta navegar /roles
(no tiene permiso)
    │
    ▼
React Router actualiza ruta
    │
    ▼
canViewModule() retorna FALSE
    │
    ▼
Renderiza <AccessDeniedPage />
    │
    ▼
Muestra mensaje
"No tienes permisos para acceder"
    │
    ▼
Botón "Volver al Inicio"
    │
    ▼
Redirige a /
```

---

## 📱 Flujo de Respuesta a Errores

```
Usuario realiza acción
        │
        ▼
    Componente hace request
        │
        ▼
┌─────────┴─────────┐
│                   │
▼                   ▼
✅ Éxito         ❌ Error
│                   │
├─ 200-299        ├─ 400 Bad Request
├─ Actualiza      ├─ 401 Unauthorized
│  datos local    ├─ 403 Forbidden
├─ Muestra        ├─ 404 Not Found
│  notificación   └─ 500 Server Error
│  verde          │
│                 ▼
│            Muestra notificación
│            roja con error
│                 │
│                 ▼
│            Si 401 (token expirado):
│            ├─ Limpia token
│            ├─ Redirige a /login
│            │
│            Si otro error:
│            └─ Muestra toast/modal
└─────────┬─────────┘
          │
          ▼
    Usuario ve resultado
```

---

## 🔄 Ciclo de Vida de Componente

```
Componente Monta
    │
    ▼
useUserRole() descodifica token
    │
    ▼
useRoutes() renderiza ruta
    │
    ▼
canViewModule() verifica permiso
│         │
NO        SÍ
│         │
▼         ▼
Mostrar   GET datos de API
error     │
          ▼
      setLoading(true)
      setData([])
          │
          ▼
      Renderiza estado "Cargando"
          │
          ▼
      Response llega
          │
      ┌───┴───┐
      │       │
     ✅      ❌
      │       │
      ▼       ▼
   setData  setError
   setLoading
   (false)
      │       │
      ├───────┤
          │
          ▼
    Renderiza estado final
    (datos o error)
          │
          ▼
   Usuario interactúa
    (edita, crea, etc.)
          │
          ▼
   POST/PUT/DELETE
          │
      ┌───┴───┐
      │       │
     ✅      ❌
      │       │
      ▼       ▼
   Actualiza  Muestra
   lista local error
      │
      └────────┬────────┘
               │
               ▼
    Componente desmonta
    (usuario navega)
```

---

## 📊 Estados Globales vs Locales

```
GLOBAL (App.tsx):
├─ token (localStorage)
├─ isLoading (inicial)
└─ userRoles (del token)

LOCAL (Componente):
├─ data (datos fetched)
├─ isLoading (mientras carga)
├─ error (mensajes error)
├─ filters (filtros aplicados)
└─ formData (datos de formulario)
```

---

Consulta también:

- **[FRONTEND-OVERVIEW.md](01-FRONTEND-OVERVIEW.md)** - Overview general
- **[RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** - Todas las rutas
- **[SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)** - Sistema de permisos
