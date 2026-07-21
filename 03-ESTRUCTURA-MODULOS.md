# Estructura de Módulos - CondoAdmin Frontend

## 📚 Descripción de Módulos

La aplicación está organizada en **6 módulos principales** con sub-módulos. Cada módulo agrupa funcionalidades relacionadas.

---

## 1. 📊 MÓDULO EXPENSAS

**Ícono**: Rectángulo amarillo  
**Ruta Base**: `/expensas*`  
**Módulos Relacionados**: `expensas`, `pagos`, `categorias-expensas`

### 1.1 Gestión de Expensas (`/expensas`)

**Componente**: `ExpensasContent`  
**API Base**: `GET/POST/PUT/DELETE /api/Expenses`

El siguiente link permite ver el proceso de creación de una nueva expensa.
https://youtu.be/-wErZIb30ag

#### Funcionalidades:

- ✅ Listar todas las expensas del condominio
- ✅ Crear nuevas expensas
- ✅ Editar expensas existentes
- ✅ Eliminar expensas
- ✅ Filtrar por:
  - Propiedad
  - Categoría
  - Estado (pagada/pendiente)
  - Rango de fechas
- ✅ Ver detalles completos
- ✅ Asociar a categorías

#### Campos Principales:

```
- ID: number (único)
- Descripción: string
- Monto: number
- Categoría: ExpenseCategory
- Propiedad: Property
- Fecha: date
- Estado: PaymentStatus
- Notas: string
```

#### Datos Relacionados:

- ExpenseCategory (Categoría)
- Property (Propiedad)
- User (Responsable)
- PaymentStatus (Estado de pago)

---

### 1.2 Pagos de Expensas (`/pagos`)

**Componente**: `PagosContent`  
**API Base**: `GET/POST/PUT/DELETE /api/ExpensePayments`

El siguiente link permite ver el proceso de pago de una expensa desde una cuenta con rol administrador.
https://youtu.be/Sx-JQ7TTMFc

El siguiente link permite ver el proceso de pago de una expensa desde una cuenta con rol de habitante.
https://youtu.be/SRjfM3IpLfk

#### Funcionalidades:

- ✅ Registrar pagos de expensas
- ✅ Listar pagos realizados
- ✅ Filtrar por:
  - Propiedad
  - Estado (pagado/pendiente)
  - Período
  - Tipo de pago
- ✅ Ver comprobantes
- ✅ Generar recibos
- ✅ Marcar como pagado
- ✅ Registrar nota de pago

#### Campos Principales:

```
- ID: number
- Expensa: Expense
- Monto: number
- Fecha de Pago: date
- Comprobante: string
- Estado: PaymentStatus
- Método de Pago: string
- Nota: string
```

#### Estados Posibles:

- Pagado: ✅ (verde)
- Pendiente: ⏳ (rojo/naranja)
- En Mora: ⚠️ (amarillo)

---

### 1.3 Categorías de Expensas (`/categorias-expensas`)

**Componente**: `ExpenseCategoriesContent`  
**API Base**: `GET/POST/PUT/DELETE /api/ExpenseCategories`

El siguiente link permite ver el proceso de configuración de una nueva categoría de expensa.
https://youtu.be/BVRbyGUlJfk

#### Funcionalidades:

- ✅ Crear categorías
- ✅ Editar categorías
- ✅ Eliminar categorías
- ✅ Listar categorías disponibles
- ✅ Asignar icono a categoría
- ✅ Ver expensas por categoría
- ✅ Activar/desactivar categorías

#### Categorías Comunes:

```
- Mantenimiento
- Servicios (Agua, Luz, Gas)
- Seguros
- Reparaciones
- Limpieza
- Personal administrativo
- Multas
```

---

## 2. 🏠 MÓDULO PROPIEDADES

**Ícono**: Casa  
**Ruta Base**: `/propiedad*`  
**Módulos Relacionados**: `propiedades`, `tipo-propiedades`

### 2.1 Gestión de Propiedades (`/propiedades`)

**Componente**: `PropiedadesContent`  
**API Base**: `GET/POST/PUT/DELETE /api/Property`

El siguiente link permite ver el proceso de configuración de una nueva categoría de expensa.
https://youtu.be/J5-mF-k9fYQ

#### Funcionalidades:

- ✅ Listar todas las propiedades
- ✅ Ver detalles completos
- ✅ Crear propiedades
- ✅ Editar información
- ✅ Filtrar por:
  - Tipo de propiedad
  - Bloque/Torre
  - Número de unidad
  - Estado
- ✅ Ver propietarios asignados
- ✅ Ver deudas pendientes
- ✅ Cambiar propietario
- ✅ Ver historial

#### Campos Principales:

```
- ID: number
- Nombre: string (ej: "Departamento 1 A Torre 2")
- Bloque: string
- Número: string
- Tipo: PropertyType
- Propietario: User
- Descripción: string
- Superficie: number (m²)
- Deudas Pendientes: number
- Estado: string (Activo/Inactivo)
```

#### Información Adicional:

- Deudas: Saldo adeudado
- Último Pago: Fecha
- Unidades: Dormitorios, baños
- Descripción: Ej: "3 dormitorios 2 baños"

---

### 2.2 Tipos de Propiedad (`/tipo-propiedades`)

**Componente**: `PropertyTypesContent`  
**API Base**: `GET/POST/PUT/DELETE /api/PropertyType`

El siguiente link permite ver el proceso de creación de un nuevo tipo de propiedad.

https://youtu.be/ql2WRUOp6qQ

#### Funcionalidades:

- ✅ Crear tipos de propiedad
- ✅ Editar tipos
- ✅ Eliminar tipos
- ✅ Ver propiedades por tipo
- ✅ Asignar icono a tipo
- ✅ Activar/desactivar

#### Tipos Comunes:

```
- Departamento
- Casa
- Oficina
- Garaje
- Baulera/Bodega
- Tienda
- Salón de Usos Múltiples
```

---

## 3. 👥 MÓDULO USUARIOS

**Ícono**: Múltiples personas  
**Ruta Base**: `/usuario*`, `/usuarios*`, `/roles*`, `/duenos*`  
**Módulos Relacionados**: `usuario`, `usuarios`, `roles`, `duenos-propiedades`

### 3.1 Mi Perfil (`/usuario`)

**Componente**: `UsuarioContent`  
**API Base**: `GET /api/Users/me`

El siguiente link permite ver el proceso de revisión de los datos de un usuario, la creación de un usuario nuevo y la asignación de roles.
https://youtu.be/tJnxTu-n5Ws

#### Funcionalidades:

- ✅ Ver perfil personal
- ✅ Editar información personal
- ✅ Ver rol asignado
- ✅ Ver propiedades asignadas
- ✅ Ver deudas personales
- ✅ Cambiar contraseña
- ✅ Ver historial de movimientos

#### Campos Visibles:

```
- Nombre: string
- Apellido: string
- Email: string
- Teléfono: string
- Documento: string
- Rol: UserRole
- Propiedades: Property[]
- Deudas: Debt[]
- Activo desde: date
```

---

### 3.2 Gestión de Usuarios (`/usuarios`)

**Componente**: `UsuariosContent`  
**API Base**: `GET/POST/PUT/DELETE /api/Users`

El siguiente link permite ver el proceso de revisión de los datos de un usuario, la creación de un usuario nuevo y la asignación de roles.
https://youtu.be/tJnxTu-n5Ws

#### Funcionalidades:

- ✅ Listar todos los usuarios
- ✅ Crear nuevos usuarios
- ✅ Editar usuarios
- ✅ Eliminar usuarios
- ✅ Asignar/cambiar rol
- ✅ Asignar propiedades
- ✅ Activar/desactivar cuenta
- ✅ Ver actividad del usuario
- ✅ Filtrar por:
  - Rol
  - Propiedad
  - Estado (activo/inactivo)

#### Campos de Usuario:

```
- ID: number
- Nombre: string
- Apellido: string
- Usuario: string (username)
- Email: string
- Teléfono: string
- Documento: string
- Rol: UserRole
- Propiedades Asignadas: Property[]
- Estado: boolean (activo)
- Fecha Registro: date
- Última Login: date
```

---

### 3.3 Gestión de Roles (`/roles`)

**Componente**: `RolesContent`  
**API Base**: `GET/POST/PUT/DELETE /api/Role`

El siguiente link permite ver el proceso de revisión de los datos de un usuario, la creación de un usuario nuevo y la asignación de roles.
https://youtu.be/tJnxTu-n5Ws

#### Funcionalidades:

- ✅ Listar roles del sistema
- ✅ Ver permisos de cada rol
- ✅ Crear nuevos roles
- ✅ Editar roles
- ✅ Eliminar roles
- ✅ Asignar/remover permisos
- ✅ Ver usuarios con rol
- ✅ Activar/desactivar rol

#### Roles del Sistema:

```
1. admin
   - Acceso a todos los módulos
   - Gestión completa de usuarios
   - Generación de reportes

2. super
   - Igual a admin + permisos adicionales
   - Gestión de roles

3. director
   - Expensas, reportes, usuarios
   - Gestión de pagos
   - Restricción: no puede eliminar

4. habitante
   - Solo ver propiedades
   - Registrar pagos
   - Ver reportes propios
   - Reservar recursos

5. auxiliar
   - Gestión de servicios
   - Registrar pagos
   - Ver reportes

6. seguridad
   - Ver propiedades
   - Registrar incidentes
   - Ver reportes de seguridad
```

#### Matriz de Permisos:

| Módulo      | Admin | Super | Director | Habitante | Auxiliar | Seguridad |
| ----------- | ----- | ----- | -------- | --------- | -------- | --------- |
| expensas    | ✅    | ✅    | ✅       | ❌        | ❌       | ❌        |
| pagos       | ✅    | ✅    | ✅       | ✅        | ✅       | ❌        |
| propiedades | ✅    | ✅    | ✅       | ✅        | ❌       | ✅        |
| usuarios    | ✅    | ✅    | ❌       | ❌        | ❌       | ❌        |
| roles       | ❌    | ✅    | ❌       | ❌        | ❌       | ❌        |
| reportes    | ✅    | ✅    | ✅       | ✅        | ✅       | ✅        |

---

### 3.4 Propietarios de Propiedades (`/duenos-propiedades`)

**Componente**: `PropertyOwnersContent`  
**API Base**: `GET/POST/PUT/DELETE /api/PropertyOwners`

El siguiente link muestra el proceso de relacionamiento de un usuario y una propiedad.
https://youtu.be/Vx7YCY52G_o

#### Funcionalidades:

- ✅ Asociar propietarios a propiedades
- ✅ Ver propiedades por propietario
- ✅ Cambiar propietario de propiedad
- ✅ Ver historial de propietarios
- ✅ Registrar transferencias
- ✅ Filtrar por:
  - Propiedad
  - Propietario
  - Estado (actual/histórico)

#### Relaciones:

```
Usuario (Propietario) ←→ Propiedad
- Un usuario puede ser propietario de múltiples propiedades
- Una propiedad puede tener un propietario
- Historial de cambios de propietario
```

---

## 4. 🏢 MÓDULO SERVICIOS

**Ícono**: Líneas de servicio  
**Ruta Base**: `/servicio*`  
**Módulos Relacionados**: `expensas-servicio`, `pagos-servicio`, `tipos-servicio`

### 4.1 Expensas de Servicio (`/expensas-servicio`)

**Componente**: `ServiceExpensesContent`  
**API Base**: `GET/POST/PUT/DELETE /api/ServiceExpenses`

#### Funcionalidades:

- ✅ Crear gastos de servicio
- ✅ Listar gastos
- ✅ Editar gastos
- ✅ Eliminar gastos
- ✅ Vincular a tipo de servicio
- ✅ Asignar a propiedades
- ✅ Filtrar por:
  - Tipo de servicio
  - Período
  - Propiedad

#### Campos:

```
- ID: number
- Tipo Servicio: ServiceType
- Descripción: string
- Monto: number
- Período: date range
- Propiedades: Property[]
- Notas: string
```

---

### 4.2 Pagos de Servicio (`/pagos-servicio`)

**Componente**: `ServicePaymentsContent`  
**API Base**: `GET/POST/PUT/DELETE /api/ServicePayments`

#### Funcionalidades:

- ✅ Registrar pagos de servicios
- ✅ Listar pagos
- ✅ Filtrar por estado
- ✅ Generar recibos
- ✅ Marcar como pagado
- ✅ Ver comprobantes

---

### 4.3 Tipos de Servicio (`/tipos-servicio`)

**Componente**: `ServiceTypesContent`  
**API Base**: `GET/POST/PUT/DELETE /api/ServiceTypes`

#### Funcionalidades:

- ✅ Crear tipos (Agua, Luz, Gas, etc.)
- ✅ Editar tipos
- ✅ Eliminar tipos
- ✅ Ver gastos por tipo
- ✅ Desactivar tipos

#### Servicios Comunes:

```
- Agua potable
- Electricidad
- Gas
- Internet
- Telefonía
- Mantenimiento general
- Seguridad
- Limpieza común
```

---

## 5. 🏋️ MÓDULO RECURSOS

**Ícono**: Círculo en cuadrado  
**Ruta Base**: `/recurso*`, `/reserva*`  
**Módulos Relacionados**: `recursos`, `reservas`

### 5.1 Recursos Compartidos (`/recursos`)

**Componente**: `ResourcesContent`  
**API Base**: `GET/POST/PUT/DELETE /api/Resources`

El siguiente link muesta el proceso de creación de un nuevo recurso compartido.
https://youtu.be/BD3DOHjVOhk

#### Funcionalidades:

- ✅ Listar recursos disponibles
- ✅ Crear recursos
- ✅ Editar detalles
- ✅ Ver reservas actuales
- ✅ Gestionar capacidades
- ✅ Establecer horarios
- ✅ Ver disponibilidad

#### Campos:

```
- ID: number
- Nombre: string (Salón, Cancha, Piscina, etc.)
- Descripción: string
- Capacidad: number
- Horarios: TimeRange
- Disponible: boolean
- Costo (si aplica): number
- Imagen/Ícono: string
```

---

### 5.2 Reservas (`/reservas`)

**Componente**: `ResourceBookingsContent`  
**API Base**: `GET/POST/PUT/DELETE /api/ResourceBookings`

El siguiente link detalla el proceso de reserva de un recurso compartido.
https://youtu.be/WkvQ4bQxS74

#### Funcionalidades:

- ✅ Ver mis reservas
- ✅ Crear nuevas reservas
- ✅ Cancelar reservas
- ✅ Ver disponibilidad
- ✅ Confirmar reservas pendientes
- ✅ Historial de reservas
- ✅ Recibir notificaciones

#### Campos:

```
- ID: number
- Recurso: Resource
- Usuario: User
- Fecha: date
- Hora Inicio: time
- Hora Fin: time
- Estado: ReservationStatus
- Notas: string
```

#### Estados:

- Confirmada ✅
- Pendiente ⏳
- Cancelada ❌

---

## 6. 📈 MÓDULO REPORTES

**Ícono**: Gráfico  
**Ruta Base**: `/reporte*`  
**Módulos Relacionados**: `reportes`

### 6.1 Reportes (`/reportes`)

**Componente**: `ReportesContent` + `ReportViewer`  
**API Base**: `GET/POST /api/Reports`

El siguiente link detalla el proceso de ejecución de reportes.
https://youtu.be/0SalZWqEVyo

#### Funcionalidades:

- ✅ Listar reportes disponibles
- ✅ Ejecutar reportes
- ✅ Personalizar filtros
- ✅ Exportar datos (PDF, Excel)
- ✅ Visualizar gráficos
- ✅ Generar reportes por período
- ✅ Guardar reportes personalizados

#### Tipos de Reportes Disponibles:

```
1. Reportes de Expensas
   - Expensas por período
   - Deudas pendientes
   - Pagos realizados
   - Análisis por categoría

2. Reportes de Propiedades
   - Listado de propiedades
   - Deudas por propiedad
   - Propietarios activos

3. Reportes de Usuarios
   - Usuarios activos
   - Actividad de usuarios
   - Historial de cambios

4. Reportes de Servicios
   - Gastos por servicio
   - Consumos por mes
   - Comparativas

5. Reportes de Recursos
   - Utilización de recursos
   - Reservas activas
   - Disponibilidad

6. Reportes Administrativos
   - Resumen general
   - Análisis financiero
   - Indicadores de gestión
```

#### Filtros Disponibles:

- Período (desde - hasta)
- Propiedad
- Usuario
- Categoría
- Estado
- Tipo

#### Exportación:

- 📄 PDF
- 📊 Excel
- 📋 CSV
- 📈 Gráficos

---

## 📋 Tabla Comparativa de Módulos

| Módulo          | Rutas | Componentes | Funcionalidades                              |
| --------------- | ----- | ----------- | -------------------------------------------- |
| **Expensas**    | 3     | 3           | CRUD Expensas, Pagos, Categorías             |
| **Propiedades** | 2     | 2           | CRUD Propiedades, Tipos                      |
| **Usuarios**    | 4     | 4           | CRUD Usuarios, Roles, Perfiles, Propietarios |
| **Servicios**   | 3     | 3           | CRUD Servicios, Pagos, Tipos                 |
| **Recursos**    | 2     | 2           | CRUD Recursos, Reservas                      |
| **Reportes**    | 1     | 2           | Generación, Exportación, Visualización       |

---

## 🔗 Relaciones Entre Módulos

```
User ←→ Property (propietario)
User ←→ Role (asignación)
Property ←→ PropertyType
Expense ← Property
Expense ← ExpenseCategory
ExpensePayment ← Expense
Resource ← ResourceBooking ← User
ServiceExpense ← ServiceType
ServicePayment ← ServiceExpense
Report ← Data (desde múltiples orígenes)
```

---

Consulta también:

- **[RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** - Detalles de cada ruta
- **[SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)** - Cómo funcionan los permisos
