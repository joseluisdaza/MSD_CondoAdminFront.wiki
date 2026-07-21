# API Endpoints y Comunicación - CondoAdmin Frontend

## 🌐 Configuración General

### Base URL

```
Desarrollo: http://localhost:7221/api
Producción: https://api.condoadmin.com/api
```

### Variables de Entorno

```env
VITE_API_BASE_URL=https://localhost:7221/api
```

### Archivo de Configuración

Ubicación: `src/api/endpoints.ts`

```typescript
export const API_BASE_URL =
  import.meta.env.VITE_API_BASE_URL || "https://localhost:7221/api";
```

---

## 🔑 Autenticación en Requests

Todos los requests (excepto login) requieren:

### Header de Autenticación

```
Authorization: Bearer <JWT_TOKEN>
```

### Ejemplo de Request Autenticado

```javascript
fetch(`${API_BASE_URL}/Expenses`, {
  method: "GET",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${token}`,
    accept: "*/*",
  },
});
```

---

## 📡 Endpoints por Módulo

### 🔐 AUTENTICACIÓN (No protegido)

#### Login

```
POST /api/Auth/Login

Body:
{
  "username": "admin@example.com",
  "password": "contraseña123"
}

Response (200):
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "expiration": "2025-07-20T10:00:00Z"
}

Errors:
- 401: Credenciales inválidas
- 400: Datos incompletos
```

#### Logout

```
POST /api/Auth/logout

Headers:
Authorization: Bearer <token>

Response (200):
{ "message": "Logged out successfully" }
```

#### Current User Info

```
GET /api/Users/me

Headers:
Authorization: Bearer <token>

Response (200):
{
  "id": 1,
  "userName": "admin@example.com",
  "email": "admin@example.com",
  "firstName": "Admin",
  "lastName": "User",
  "roles": ["admin"]
}
```

#### Auth Health Check

```
GET /api/AuthHealthCheck

Response (200):
{ "status": "ok" }
```

---

### 📊 EXPENSAS

#### Listar Expensas

```
GET /api/Expenses

Query Parameters:
- pageNumber: int (default: 1)
- pageSize: int (default: 10)
- filterByProperty: int (optional)
- filterByStatus: string (optional)
- startDate: date (optional)
- endDate: date (optional)

Response (200):
{
  "pageNumber": 1,
  "pageSize": 10,
  "totalCount": 45,
  "data": [
    {
      "id": 1,
      "description": "Mantenimiento general",
      "amount": 5000.00,
      "category": { "id": 1, "name": "Mantenimiento" },
      "property": { "id": 1, "name": "Departamento 1 A Torre 2" },
      "date": "2025-07-15",
      "status": "Pendiente",
      "notes": "Reparación de tuberías"
    }
  ]
}
```

#### Crear Expensa

```
POST /api/Expenses

Body:
{
  "description": "Limpieza común",
  "amount": 1500.00,
  "categoryId": 3,
  "propertyId": 1,
  "date": "2025-07-20",
  "notes": "Limpieza de fachada"
}

Response (201):
{
  "id": 46,
  "description": "Limpieza común",
  "amount": 1500.00,
  ...
}

Errors:
- 400: Validación fallida
- 404: Propiedad o categoría no encontrada
```

#### Actualizar Expensa

```
PUT /api/Expenses/{id}

Body:
{
  "description": "Limpieza común actualizada",
  "amount": 1600.00,
  ...
}

Response (200):
{ "id": 46, ... }

Errors:
- 404: Expensa no encontrada
```

#### Eliminar Expensa

```
DELETE /api/Expenses/{id}

Response (204): No content

Errors:
- 404: Expensa no encontrada
```

---

### 💰 PAGOS DE EXPENSAS

#### Listar Pagos

```
GET /api/ExpensePayments

Query Parameters:
- pageNumber: int
- pageSize: int
- filterByProperty: int (optional)
- filterByStatus: string (optional)
- startDate: date (optional)
- endDate: date (optional)

Response (200):
{
  "data": [
    {
      "id": 1,
      "expenseId": 5,
      "amount": 300.00,
      "paymentDate": "2025-07-08",
      "voucher": "REC-001",
      "status": "Pagado",
      "paymentMethod": "Transferencia",
      "note": "Pago del departamento"
    }
  ]
}
```

#### Registrar Pago

```
POST /api/ExpensePayments

Body:
{
  "expenseId": 5,
  "amount": 300.00,
  "paymentDate": "2025-07-20",
  "voucher": "REC-002",
  "paymentMethod": "Efectivo",
  "note": "Pago recibido"
}

Response (201):
{ "id": 2, ... }
```

#### Actualizar Pago

```
PUT /api/ExpensePayments/{id}

Body: (igual a POST)

Response (200): { ... }
```

#### Eliminar Pago

```
DELETE /api/ExpensePayments/{id}

Response (204): No content
```

---

### 📋 CATEGORÍAS DE EXPENSAS

#### Listar Categorías

```
GET /api/ExpenseCategories

Response (200):
[
  { "id": 1, "name": "Mantenimiento", "description": "..." },
  { "id": 2, "name": "Servicios", "description": "..." },
  { "id": 3, "name": "Limpieza", "description": "..." }
]
```

#### Crear Categoría

```
POST /api/ExpenseCategories

Body:
{
  "name": "Seguros",
  "description": "Pólizas de seguros"
}

Response (201): { "id": 4, ... }
```

#### Actualizar Categoría

```
PUT /api/ExpenseCategories/{id}

Body: { "name": "Seguros Updated" }

Response (200): { ... }
```

#### Eliminar Categoría

```
DELETE /api/ExpenseCategories/{id}

Response (204): No content
```

---

### 🏠 PROPIEDADES

#### Listar Propiedades

```
GET /api/Property

Query Parameters:
- pageNumber: int
- pageSize: int
- filterByType: int (optional)
- filterByStatus: string (optional)

Response (200):
{
  "data": [
    {
      "id": 1,
      "name": "Departamento 1 A Torre 2",
      "block": "A",
      "number": "1A",
      "type": { "id": 1, "name": "Departamento" },
      "owner": { "id": 5, "name": "Juan Pérez" },
      "description": "3 dormitorios 2 baños",
      "surface": 120,
      "pendingDebts": 300.00,
      "status": "Activo"
    }
  ]
}
```

#### Crear Propiedad

```
POST /api/Property

Body:
{
  "name": "Departamento 2 B Torre 2",
  "block": "B",
  "number": "2B",
  "typeId": 1,
  "description": "2 dormitorios 1 baño",
  "surface": 85
}

Response (201): { "id": 2, ... }
```

#### Actualizar Propiedad

```
PUT /api/Property/{id}

Body: { "name": "Departamento 2 B Torre 3", ... }

Response (200): { ... }
```

#### Eliminar Propiedad

```
DELETE /api/Property/{id}

Response (204): No content
```

---

### 🏷️ TIPOS DE PROPIEDAD

#### Listar Tipos

```
GET /api/PropertyType

Response (200):
[
  { "id": 1, "name": "Departamento" },
  { "id": 2, "name": "Casa" },
  { "id": 3, "name": "Oficina" }
]
```

#### Crear Tipo

```
POST /api/PropertyType

Body:
{
  "name": "Garaje",
  "description": "Espacio de estacionamiento"
}

Response (201): { "id": 4, ... }
```

---

### 👥 USUARIOS

#### Listar Usuarios

```
GET /api/Users

Query Parameters:
- pageNumber: int
- pageSize: int
- filterByRole: string (optional)
- filterByStatus: string (optional)

Response (200):
{
  "data": [
    {
      "id": 1,
      "userName": "admin@example.com",
      "firstName": "Admin",
      "lastName": "User",
      "email": "admin@example.com",
      "phone": "1234567890",
      "document": "12345678",
      "roles": ["admin"],
      "isActive": true,
      "registeredDate": "2024-01-01",
      "lastLogin": "2025-07-20"
    }
  ]
}
```

#### Crear Usuario

```
POST /api/Users

Body:
{
  "userName": "juan.perez@example.com",
  "firstName": "Juan",
  "lastName": "Pérez",
  "email": "juan.perez@example.com",
  "password": "TempPassword123!",
  "phone": "5551234567",
  "document": "87654321",
  "roles": ["habitante"]
}

Response (201): { "id": 10, ... }
```

#### Actualizar Usuario

```
PUT /api/Users/{id}

Body:
{
  "firstName": "Juan",
  "lastName": "Pérez Updated",
  "email": "juan.perez@example.com",
  "phone": "5551234567"
}

Response (200): { ... }
```

#### Cambiar Contraseña

```
POST /api/Users/{id}/ChangePassword

Body:
{
  "currentPassword": "old123",
  "newPassword": "new123!"
}

Response (200): { "message": "Password changed" }
```

#### Eliminar Usuario

```
DELETE /api/Users/{id}

Response (204): No content
```

---

### 🔐 ROLES

#### Listar Roles

```
GET /api/Role

Response (200):
[
  {
    "id": 1,
    "name": "admin",
    "description": "Administrador",
    "permissions": ["expensas.read", "expensas.write", ...]
  }
]
```

#### Crear Rol

```
POST /api/Role

Body:
{
  "name": "gerente",
  "description": "Gerente de propiedad",
  "permissions": ["expensas.read", "users.read"]
}

Response (201): { "id": 7, ... }
```

#### Actualizar Rol

```
PUT /api/Role/{id}

Body: { "permissions": [...] }

Response (200): { ... }
```

---

### 👨‍💼 PROPIETARIOS

#### Listar Propietarios

```
GET /api/PropertyOwners

Response (200):
[
  {
    "id": 1,
    "propertyId": 1,
    "userId": 5,
    "startDate": "2023-01-01",
    "endDate": null,
    "isCurrent": true
  }
]
```

#### Asignar Propietario

```
POST /api/PropertyOwners

Body:
{
  "propertyId": 1,
  "userId": 5,
  "startDate": "2025-07-20"
}

Response (201): { "id": 1, ... }
```

#### Cambiar Propietario

```
PUT /api/PropertyOwners/{id}

Body:
{
  "endDate": "2025-07-20",
  "newUserId": 6,
  "newStartDate": "2025-07-21"
}

Response (200): { ... }
```

---

### 🏢 SERVICIOS

#### Listar Tipos de Servicio

```
GET /api/ServiceTypes

Response (200):
[
  { "id": 1, "name": "Agua" },
  { "id": 2, "name": "Electricidad" },
  { "id": 3, "name": "Gas" }
]
```

#### Listar Expensas de Servicio

```
GET /api/ServiceExpenses

Response (200):
[
  {
    "id": 1,
    "serviceTypeId": 1,
    "description": "Consumo de agua mes",
    "amount": 5000.00,
    "period": "2025-07",
    "properties": [1, 2, 3]
  }
]
```

#### Crear Expensa de Servicio

```
POST /api/ServiceExpenses

Body:
{
  "serviceTypeId": 1,
  "description": "Agua mes de julio",
  "amount": 5000.00,
  "period": "2025-07",
  "propertyIds": [1, 2, 3]
}

Response (201): { "id": 1, ... }
```

#### Listar Pagos de Servicio

```
GET /api/ServicePayments

Response (200):
[
  {
    "id": 1,
    "serviceExpenseId": 1,
    "propertyId": 1,
    "amount": 150.00,
    "paymentDate": "2025-07-10",
    "status": "Pagado"
  }
]
```

---

### 🏋️ RECURSOS

#### Listar Recursos

```
GET /api/Resources

Response (200):
[
  {
    "id": 1,
    "name": "Salón de Usos Múltiples",
    "description": "Para reuniones y eventos",
    "capacity": 100,
    "scheduleStart": "08:00",
    "scheduleEnd": "22:00",
    "isAvailable": true,
    "cost": 500.00
  }
]
```

#### Crear Recurso

```
POST /api/Resources

Body:
{
  "name": "Cancha de Tenis",
  "description": "Cancha de tenis iluminada",
  "capacity": 4,
  "scheduleStart": "07:00",
  "scheduleEnd": "21:00",
  "cost": 200.00
}

Response (201): { "id": 3, ... }
```

#### Listar Reservas

```
GET /api/ResourceBookings

Query Parameters:
- pageNumber: int
- pageSize: int
- resourceId: int (optional)
- status: string (optional)

Response (200):
[
  {
    "id": 1,
    "resourceId": 1,
    "userId": 5,
    "date": "2025-07-25",
    "startTime": "14:00",
    "endTime": "16:00",
    "status": "Confirmado",
    "notes": "Reunión de junta"
  }
]
```

#### Crear Reserva

```
POST /api/ResourceBookings

Body:
{
  "resourceId": 1,
  "date": "2025-07-25",
  "startTime": "14:00",
  "endTime": "16:00",
  "notes": "Reunión de junta"
}

Response (201): { "id": 1, ... }
```

#### Mis Reservas

```
GET /api/ResourceBookings/MyBookings

Response (200):
[
  { "id": 1, ... (reservas del usuario actual) }
]
```

#### Cancelar Reserva

```
DELETE /api/ResourceBookings/{id}

Response (204): No content
```

---

### 📈 REPORTES

#### Listar Reportes Disponibles

```
GET /api/Reports

Response (200):
[
  {
    "id": 1,
    "name": "Expensas por Período",
    "description": "Análisis de expensas ...",
    "category": "Financiero"
  }
]
```

#### Ejecutar Reporte

```
POST /api/Reports/{reportId}/Execute

Body:
{
  "startDate": "2025-07-01",
  "endDate": "2025-07-31",
  "propertyId": 1,
  "categoryId": null,
  "format": "json"
}

Response (200):
{
  "title": "Expensas por Período",
  "generatedDate": "2025-07-20",
  "data": [
    { "date": "2025-07-15", "category": "Mantenimiento", "amount": 5000 }
  ],
  "summary": { "totalAmount": 15000, "averagePerDay": 500 }
}
```

#### Reporte por Nombre

```
GET /api/Reports/ByName/{reportName}

Response (200):
{ "id": 1, "name": "...", ... }
```

---

## ⚠️ Códigos de Estado HTTP

### Éxito

```
200 OK              - Request exitoso (GET, PUT, POST)
201 Created         - Recurso creado (POST)
204 No Content      - Sin contenido (DELETE)
```

### Errores de Cliente

```
400 Bad Request     - Datos inválidos
401 Unauthorized    - Token expirado/inválido
403 Forbidden       - Permiso denegado
404 Not Found       - Recurso no existe
422 Unprocessable   - Validación fallida
```

### Errores del Servidor

```
500 Internal Server Error   - Error del backend
503 Service Unavailable     - Servicio no disponible
```

---

## 📝 Manejo de Errores

### Response de Error Típico

```json
{
  "status": 400,
  "message": "Validación fallida",
  "errors": {
    "amount": ["El monto debe ser mayor a 0"],
    "propertyId": ["La propiedad no existe"]
  }
}
```

### Implementación en Frontend

```typescript
try {
  const response = await fetch(url, options);

  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.message || "Error desconocido");
  }

  const data = await response.json();
  return data;
} catch (error) {
  console.error("Error:", error.message);
  // Mostrar notificación al usuario
}
```

---

## 🔄 Rate Limiting y Paginación

### Paginación

```
Query Parameters:
- pageNumber: int (default: 1)
- pageSize: int (default: 10, max: 100)

Response estructura:
{
  "pageNumber": 1,
  "pageSize": 10,
  "totalCount": 250,
  "totalPages": 25,
  "data": [...]
}
```

### Rate Limiting

```
Límite: 100 requests por minuto
Headers en response:
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1626800000
```

---

## 🔐 Seguridad

### CORS

```
Se requiere que el frontend esté registrado en CORS
del backend para hacer requests
```

### Token Expiration

```
JWT Token expira en: 24 horas (configurable)
Si expira: 401 Unauthorized → Redirige a /login
```

### HTTPS en Producción

```
Todos los requests deben ir por HTTPS
En desarrollo: http es permitido
```

---

## 📊 Ejemplo Completo: Flujo de Crear Expensa

```typescript
// 1. Preparar datos
const expensaData = {
  description: "Mantenimiento general",
  amount: 5000,
  categoryId: 1,
  propertyId: 1,
  date: "2025-07-20",
  notes: "Reparación de tuberías",
};

// 2. Hacer POST request
const response = await fetch(`${API_BASE_URL}/Expenses`, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${token}`,
    accept: "*/*",
  },
  body: JSON.stringify(expensaData),
});

// 3. Validar respuesta
if (!response.ok) {
  const error = await response.json();
  console.error("Error:", error.message);
  return;
}

// 4. Procesar datos
const newExpensa = await response.json();
console.log("Expensa creada:", newExpensa);

// 5. Actualizar UI
setExpensas([...expensas, newExpensa]);
showNotification("Expensa creada exitosamente");
```

---

Más detalles:

- **[01-FRONTEND-OVERVIEW.md](01-FRONTEND-OVERVIEW.md)** - Overview general
- **[04-SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)** - Headers de autenticación
