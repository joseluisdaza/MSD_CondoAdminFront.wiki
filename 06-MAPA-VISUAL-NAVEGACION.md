# Mapa Visual de Navegación - CondoAdmin Frontend

## 🎨 Vista General Interactiva

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         🔐 PÁGINA DE LOGIN (/login)                        │
│                                                                             │
│                    Usuario: [ _________________ ]                          │
│                    Contraseña: [ _________________ ]                       │
│                                                                             │
│                         [  INGRESAR  ]                                     │
│                                                                             │
└────────────────────────────────────────────────────────────────────────────┘
                                     │
                                 (token OK)
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                   📱 LANDING PAGE (/) - DASHBOARD PRINCIPAL                     │
├──────────────────────┬────────────────────────────────────────────────────────┤
│                      │                                                        │
│   SIDEBAR            │              AREA DE CONTENIDO PRINCIPAL               │
│   ═══════════        │              ════════════════════════════              │
│                      │                                                        │
│ 📊 EXPENSAS      ▶   │  Componente dinámico según ruta:                       │
│   ├─ Expensas    │   │  - InicioContent                                       │
│   ├─ Pagos       │   │  - ExpensasContent                                     │
│   └─ Categorías  │   │  - PagosContent                                        │
│                      │  - PropiedadesContent                                  │
│ 🏠 PROPIEDADES   ▶   │  - UsuariosContent                                     │
│   ├─ Propiedades │   │  - RolesContent                                        │
│   └─ Tipos       │   │  - ReportesContent                                     │
│                      │  - ... más componentes                                 │
│ 👥 USUARIOS      ▶   │                                                        │
│   ├─ Usuario     │   │  Cada componente maneja:                               │
│   ├─ Usuarios    │   │  - Listado de datos                                    │
│   ├─ Roles       │   │  - CRUD (Crear, Leer, Actualizar, Borrar)              │
│   └─ Propietarios    │  - Filtros y búsqueda                                  │
│                      │  - Tablas y formularios                                │
│ 🏢 SERVICIOS     ▶   │                                                        │
│   ├─ Expensas    │   │                                                        │
│   ├─ Pagos       │   │                                                        │
│   └─ Tipos       │   │                                                        │
│                      │                                                        │
│ 🏋️ RECURSOS      ▶   │   ┌─────────────────────────────────────┐              │
│   ├─ Compartidos │   │   │ 📊 GRÁFICO DE PAGOS                 │              │
│   └─ Reservas    │   │   │        ┃                             │              │
│                      │   │     ┃┃ │ ┃                           │              │
│ 📈 REPORTES      ▶   │   │   ┃ ┃ │ ┃ ┃                         │              │
│   └─ Reportes   │   │   │ ┃ ┃ │ ┃ ┃ ┃                         │              │
│                      │   └─────────────────────────────────────┘              │
│ [👤 Usuario]         │                                                        │
│ [🚪 Logout]          │   ┌─────────────────────────────────────┐              │
│                      │   │ 💰 RESUMEN FINANCIERO               │              │
│                      │   │ Deudas Pendientes: Bs 5,000         │              │
│                      │   │ Pagos Realizados: Bs 12,000         │              │
│                      │   │ Próximo Vencimiento: 30/08/2025     │              │
│                      │   └─────────────────────────────────────┘              │
│                      │                                                        │
└──────────────────────┴────────────────────────────────────────────────────────┘
```

---

## 🗺️ Árbol de Navegación Completo

```
LOGIN (/login)
    │
    ▼ (Token válido)

DASHBOARD (/)
    │
    ├─ 📊 EXPENSAS (grupo expandible)
    │   ├─ Expensas (/expensas)
    │   │   └─ [Lista de expensas con CRUD]
    │   │       ├─ Filtrar por propiedad
    │   │       ├─ Filtrar por estado
    │   │       ├─ Crear expensa
    │   │       ├─ Editar expensa
    │   │       └─ Eliminar expensa
    │   │
    │   ├─ Pagos (/pagos)
    │   │   └─ [Registro de pagos]
    │   │       ├─ Registrar pago
    │   │       ├─ Ver comprobantes
    │   │       └─ Generar recibos
    │   │
    │   └─ Categorías (/categorias-expensas)
    │       └─ [Gestión de categorías]
    │           ├─ Crear categoría
    │           ├─ Editar categoría
    │           └─ Eliminar categoría
    │
    ├─ 🏠 PROPIEDADES (grupo expandible)
    │   ├─ Propiedades (/propiedades)
    │   │   └─ [Catálogo de propiedades]
    │   │       ├─ Ver detalles
    │   │       ├─ Editar propiedad
    │   │       ├─ Ver deudas
    │   │       ├─ Cambiar propietario
    │   │       └─ Ver historial
    │   │
    │   └─ Tipos (/tipo-propiedades)
    │       └─ [Gestión de tipos]
    │           ├─ Crear tipo
    │           ├─ Editar tipo
    │           └─ Eliminar tipo
    │
    ├─ 👥 USUARIOS (grupo expandible)
    │   ├─ Perfil (/usuario)
    │   │   └─ [Mi perfil personal]
    │   │       ├─ Ver información
    │   │       ├─ Editar perfil
    │   │       └─ Ver propiedades
    │   │
    │   ├─ Usuarios (/usuarios)
    │   │   └─ [Gestión de usuarios]
    │   │       ├─ Crear usuario
    │   │       ├─ Editar usuario
    │   │       ├─ Asignar rol
    │   │       ├─ Asignar propiedades
    │   │       └─ Eliminar usuario
    │   │
    │   ├─ Roles (/roles)
    │   │   └─ [Gestión de roles]
    │   │       ├─ Ver rol
    │   │       ├─ Editar permisos
    │   │       ├─ Crear rol
    │   │       └─ Eliminar rol
    │   │
    │   └─ Propietarios (/duenos-propiedades)
    │       └─ [Gestión de propietarios]
    │           ├─ Asociar propietario
    │           ├─ Cambiar propietario
    │           └─ Ver historial
    │
    ├─ 🏢 SERVICIOS (grupo expandible)
    │   ├─ Expensas (/expensas-servicio)
    │   │   └─ [Expensas de servicios]
    │   │       ├─ Crear gasto
    │   │       ├─ Editar gasto
    │   │       └─ Eliminar gasto
    │   │
    │   ├─ Pagos (/pagos-servicio)
    │   │   └─ [Pagos de servicios]
    │   │       ├─ Registrar pago
    │   │       └─ Ver historial
    │   │
    │   └─ Tipos (/tipos-servicio)
    │       └─ [Tipos de servicios]
    │           ├─ Crear tipo
    │           ├─ Editar tipo
    │           └─ Eliminar tipo
    │
    ├─ 🏋️ RECURSOS (grupo expandible)
    │   ├─ Compartidos (/recursos)
    │   │   └─ [Gestión de recursos]
    │   │       ├─ Ver recursos
    │   │       ├─ Crear recurso
    │   │       ├─ Editar recurso
    │   │       └─ Ver disponibilidad
    │   │
    │   └─ Reservas (/reservas)
    │       └─ [Sistema de reservas]
    │           ├─ Ver mis reservas
    │           ├─ Crear reserva
    │           ├─ Cancelar reserva
    │           └─ Confirmar reserva
    │
    ├─ 📈 REPORTES (grupo expandible)
    │   └─ Reportes (/reportes)
    │       └─ [Generación de reportes]
    │           ├─ Seleccionar reporte
    │           ├─ Aplicar filtros
    │           ├─ Visualizar datos
    │           └─ Exportar (PDF, Excel)
    │
    └─ [👤 Mi Cuenta / 🚪 Logout]

ACCESO DENEGADO (/access-denied)
    └─ [Cuando intenta acceder sin permisos]

NO ENCONTRADO (*)
    └─ [Rutas inválidas]
```

---

## 🔄 Ciclos de Navegación Comunes

### Ciclo 1: Revisar Deudas y Pagar

```
Dashboard (/)
    ↓
Expensas → /expensas
    ↓
Selecciona propiedad
    ↓
Ve deuda: Bs 300
    ↓
Propiedades → /propiedades
    ↓
Selecciona propiedad (mismo registro)
    ↓
Ve deudas pendientes destacadas
    ↓
Click "Registrar Pago"
    ↓
Pagos → /pagos
    ↓
Formulario abre con propiedad preseleccionada
    ↓
Ingresa datos de pago
    ↓
Click "Confirmar"
    ↓
Backend procesa
    ↓
Vuelve a Pagos (lista actualizada)
```

### Ciclo 2: Crear Usuario y Asignarlo a Propiedad

```
Dashboard (/)
    ↓
Usuarios → /usuarios
    ↓
Click "Nuevo Usuario"
    ↓
Completa formulario
    ↓
Click "Guardar"
    ↓
Backend crea usuario
    ↓
Modal: "Asignar Propiedades"
    ↓
Propietarios → /duenos-propiedades
    ↓
Selecciona propiedad
    ↓
Asigna nuevo usuario como propietario
    ↓
Click "Guardar"
    ↓
Vuelve a Usuarios (usuario ahora aparece con propiedades)
```

### Ciclo 3: Generar Reporte y Exportar

```
Dashboard (/)
    ↓
Reportes → /reportes
    ↓
Click en reporte "Deudas por Período"
    ↓
Formulario de filtros abre
    ├─ Período: Julio 2025
    ├─ Propiedad: Todos
    └─ Estado: Pendientes
    ↓
Click "Generar"
    ↓
ReportViewer carga
    ↓
Muestra tabla + gráficos
    ↓
Click "Descargar PDF"
    ↓
Archivo descargado
```

---

## 📊 Matriz de Acceso por Rol

```
┌────────────────┬──────┬──────┬────────┬──────────┬──────────┬──────────┐
│ RUTA           │ Admin│ Super│Director│Habitante │ Auxiliar │Seguridad │
├────────────────┼──────┼──────┼────────┼──────────┼──────────┼──────────┤
│ /              │ ✅   │ ✅   │ ✅     │ ✅       │ ✅       │ ✅       │
│ /expensas      │ ✅   │ ✅   │ ✅     │ ❌       │ ❌       │ ❌       │
│ /pagos         │ ✅   │ ✅   │ ✅     │ ✅       │ ✅       │ ❌       │
│ /propiedades   │ ✅   │ ✅   │ ✅     │ 🔒       │ ✅       │ ✅       │
│ /usuarios      │ ✅   │ ✅   │ 🔒     │ ❌       │ 🔒       │ ❌       │
│ /usuario       │ ✅   │ ✅   │ ✅     │ ✅       │ ✅       │ ✅       │
│ /roles         │ ❌   │ ✅   │ ❌     │ ❌       │ ❌       │ ❌       │
│ /reportes      │ ✅   │ ✅   │ ✅     │ 🔒       │ ✅       │ 🔒       │
│ /recursos      │ ✅   │ ✅   │ ✅     │ ✅       │ ✅       │ ✅       │
│ /reservas      │ ✅   │ ✅   │ ✅     │ ✅       │ ✅       │ ❌       │
└────────────────┴──────┴──────┴────────┴──────────┴──────────┴──────────┘

✅ = Acceso completo
🔒 = Acceso restringido
❌ = Sin acceso
```

---

## 🎯 Flujos por Tipo de Usuario

### 👤 HABITANTE (Residente)

```
Login (/login)
    ↓
Dashboard (/)
    ├─ Ver mis propiedades (propias)
    ├─ Registrar mis pagos
    ├─ Ver mis reportes
    └─ Reservar recursos

Flujo típico:
1. Login
2. Dashboard → Ver deudas
3. Propiedades → Ver propias
4. Pagos → Registrar pago
5. Recursos → Reservar espacio
```

### 🏢 AUXILIAR (Personal)

```
Login (/login)
    ↓
Dashboard (/)
    ├─ Gestionar servicios
    ├─ Registrar pagos
    ├─ Ver propiedades
    └─ Generar reportes

Flujo típico:
1. Login
2. Dashboard → Resumen
3. Servicios → Gestionar
4. Pagos → Registrar pagos
5. Reportes → Consultar datos
```

### 👔 DIRECTOR (Administración)

```
Login (/login)
    ↓
Dashboard (/)
    ├─ Ver expensas (lectura)
    ├─ Registrar pagos
    ├─ Analizar reportes
    ├─ Ver usuarios (lectura)
    └─ NO puede crear/editar usuarios

Flujo típico:
1. Login
2. Dashboard → Análisis
3. Expensas → Revisar (no editar)
4. Reportes → Generar análisis
5. Usuarios → Ver (no editar)
```

### 🔑 ADMIN (Administrador)

```
Login (/login)
    ↓
Dashboard (/)
    ├─ Gestión completa de:
    │  ├─ Expensas
    │  ├─ Propiedades
    │  ├─ Usuarios
    │  ├─ Servicios
    │  ├─ Recursos
    │  └─ Reportes
    └─ NO puede gestionar roles

Flujo típico:
1. Login
2. Dashboard → Administración
3. Usuarios → Crear/editar
4. Propiedades → Gestionar
5. Expensas → Control completo
```

### ⭐ SUPER (Super Admin)

```
Login (/login)
    ↓
Dashboard (/)
    ├─ Acceso a TODO (incluido):
    │  ├─ Roles → Gestión completa
    │  ├─ Permisos → Editar
    │  └─ Funciones avanzadas
    └─ Control total del sistema

Flujo típico:
1. Login
2. Dashboard → Control total
3. Roles → Gestionar permisos
4. Usuarios → Administración
5. Auditoría → Ver logs
```

### 🔒 SEGURIDAD (Vigilancia)

```
Login (/login)
    ↓
Dashboard (/)
    ├─ Ver propiedades
    ├─ Registrar incidentes
    ├─ Ver reportes seguridad
    └─ NO acceso a datos financieros

Flujo típico:
1. Login
2. Dashboard → Resumen seguridad
3. Propiedades → Vigilancia
4. Reportes → Seguridad
5. Incidentes → Registrar
```

---

## 🔀 Transiciones Comunes Entre Rutas

```
/expensas ←→ /pagos
  ↓ ↑
  └─ Rápido (mismo módulo, dato relacionado)

/propiedades ←→ /usuarios
  ↓ ↑
  └─ Intermedio (módulos diferentes)

/reportes ←→ /expensas
  ↓ ↑
  └─ Con contexto (datos del reporte → origen)

/usuario ←→ /dashboard
  ↓ ↑
  └─ Siempre disponible (perfil ↔ inicio)
```

---

## 💡 Consejos de Navegación

1. **Usa el Sidebar**: Todos los módulos están ahí, expandibles
2. **Breadcrumbs**: Algunos componentes muestran dónde estás
3. **Búsqueda**: Muchos listados tienen filtros
4. **Botones de Acción**: Los botones indican qué puedes hacer
5. **Notificaciones**: Alertas te avisan de éxito/error
6. **Volver Atrás**: El navegador mantiene historial

---

## 📱 Responsive Design

La navegación es responsiva:

- **Desktop (1200px+)**: Sidebar completo
- **Tablet (768px+)**: Sidebar colapsable
- **Mobile (-768px)**: Menú en hamburguesa

---

Consulta los documentos detallados para más información:

- **[02-RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** - Rutas detalladas
- **[03-ESTRUCTURA-MODULOS.md](03-ESTRUCTURA-MODULOS.md)** - Módulos
- **[04-SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)** - Permisos
- **[05-FLUJO-NAVEGACION.md](05-FLUJO-NAVEGACION.md)** - Flujos técnicos
