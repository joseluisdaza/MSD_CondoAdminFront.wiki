# Sistema de Roles y Permisos - CondoAdmin Frontend

## 🔐 Autenticación y Autorización

El sistema CondoAdmin implementa un modelo de autenticación basado en **JWT Token** y autorización basada en **Roles y Módulos**.

---

## 🔑 Flujo de Autenticación

### 1. Login

```
┌─────────────────────────────────────────────┐
│  Usuario ingresa Usuario/Contraseña         │
└────────────────┬────────────────────────────┘
                 │
                 ▼
     ┌──────────────────────────┐
     │ POST /api/Auth/Login     │
     │ (sin autenticación)      │
     └──────────────┬───────────┘
                    │
      ┌─────────────┴──────────────┐
      │                            │
      ▼                            ▼
  ✅ Credenciales Válidas    ❌ Credenciales Inválidas
  Backend retorna JWT Token   Mostrar error
      │
      ▼
┌─────────────────────────┐
│ localStorage.setItem    │
│ ('authToken', token)    │
└────────────┬────────────┘
             │
             ▼
  Token guardado en navegador
  Aplicación renderiza LandingPage
```

### 2. Estructura del JWT Token

```
Header.Payload.Signature

Payload contiene:
{
  "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier": "1",
  "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name": "admin@example.com",
  "http://schemas.microsoft.com/ws/2008/06/identity/claims/role": "admin",
  "exp": 1234567890,
  "iss": "CondominioAPI",
  "aud": "CondominioAPI"
}
```

### 3. Descodificación del Token

```typescript
// Extrae roles del token
const tokenPayload = token.split(".")[1]; // Segunda parte del JWT
const decodedToken = JSON.parse(atob(tokenPayload));

// Obtiene información del usuario
const userId = decodedToken["...nameidentifier"];
const userName = decodedToken["...name"];
let roles = decodedToken["...role"];

// Normaliza a array si es necesario
if (typeof roles === "string") {
  roles = [roles];
}
```

### 4. Almacenamiento del Token

- **Ubicación**: `localStorage`
- **Clave**: `authToken`
- **Duración**: Mientras no se borre el navegador
- **Persistencia**: Se recupera automáticamente en la siguiente sesión

---

## 👥 Roles del Sistema

El sistema define **6 roles** con diferentes niveles de acceso:

### 1. **Admin**

**Descripción**: Administrador del condominio  
**Nivel**: 4/5

#### Permisos:

- ✅ Gestión completa de expensas
- ✅ Registrar pagos
- ✅ Gestión completa de propiedades
- ✅ Gestión de usuarios (crear, editar, eliminar)
- ✅ Asignar roles
- ✅ Gestión de servicios
- ✅ Gestión de recursos
- ✅ Generación de reportes completos
- ❌ Gestión de roles (reservado para super)

#### Acceso a Módulos:

```
✅ expensas
✅ pagos
✅ categorias-expensas
✅ propiedades
✅ tipo-propiedades
✅ usuarios
✅ usuario (propio)
✅ duenos-propiedades
✅ expensas-servicio
✅ pagos-servicio
✅ tipos-servicio
✅ recursos
✅ reservas
✅ reportes
```

---

### 2. **Super**

**Descripción**: Super administrador (máximas permisos)  
**Nivel**: 5/5

#### Permisos:

- ✅ TODO lo que hace admin, PLUS:
- ✅ Gestión de roles
- ✅ Creación de nuevos roles
- ✅ Modificación de permisos del sistema
- ✅ Acceso a funciones avanzadas
- ✅ Control de auditoría completo

#### Acceso a Módulos:

```
✅ TODOS los módulos
✅ Funciones administrativas adicionales
```

---

### 3. **Director**

**Descripción**: Director o junta directiva  
**Nivel**: 3/5

#### Permisos:

- ✅ Ver expensas del condominio
- ✅ Registrar pagos
- ✅ Ver propiedades
- ✅ Ver usuarios (solo vista, no editar)
- ✅ Generación de reportes administrativos
- ✅ Gestión de servicios (solo vista)
- ✅ Ver recursos
- ❌ Crear/editar usuarios
- ❌ Gestionar roles
- ❌ Eliminar datos (restricción crítica)

#### Acceso a Módulos:

```
✅ expensas
✅ pagos
✅ categorias-expensas
✅ propiedades
✅ tipo-propiedades
⚠️ usuarios (solo lectura)
✅ usuario (propio)
⚠️ duenos-propiedades (solo lectura)
✅ expensas-servicio
✅ pagos-servicio
✅ tipos-servicio
✅ recursos
✅ reservas
✅ reportes
```

---

### 4. **Habitante**

**Descripción**: Residente/Propietario  
**Nivel**: 1/5

#### Permisos:

- ✅ Ver sus propiedades
- ✅ Registrar sus propios pagos
- ✅ Ver sus propios reportes
- ✅ Reservar recursos compartidos
- ✅ Ver su perfil
- ✅ Editar su perfil
- ❌ Ver datos de otros usuarios
- ❌ Gestionar otros usuarios
- ❌ Gestionar expensas
- ❌ Ver información de seguridad

#### Acceso a Módulos:

```
⚠️ expensas (solo propias)
✅ pagos (registrar propios)
❌ categorias-expensas
⚠️ propiedades (solo propias)
❌ tipo-propiedades
❌ usuarios (gestión)
✅ usuario (perfil propio)
❌ duenos-propiedades
❌ expensas-servicio
⚠️ pagos-servicio (solo propios)
❌ tipos-servicio
✅ recursos
✅ reservas (propias)
⚠️ reportes (solo propios)
```

---

### 5. **Auxiliar**

**Descripción**: Personal auxiliar/administrativo  
**Nivel**: 2/5

#### Permisos:

- ✅ Gestión de servicios
- ✅ Registrar pagos
- ✅ Ver propiedades
- ✅ Ver usuarios (solo vista)
- ✅ Generar reportes administrativos
- ✅ Ver su perfil
- ❌ Gestionar usuarios
- ❌ Gestionar expensas
- ❌ Acceder a roles

#### Acceso a Módulos:

```
❌ expensas
✅ pagos
❌ categorias-expensas
✅ propiedades
❌ tipo-propiedades
⚠️ usuarios (solo lectura)
✅ usuario (perfil propio)
❌ duenos-propiedades
✅ expensas-servicio
✅ pagos-servicio
✅ tipos-servicio
✅ recursos
✅ reservas
✅ reportes
```

---

### 6. **Seguridad**

**Descripción**: Personal de seguridad  
**Nivel**: 1/5

#### Permisos:

- ✅ Ver propiedades
- ✅ Registrar incidentes
- ✅ Ver reportes de seguridad
- ✅ Ver su perfil
- ❌ Ver información financiera
- ❌ Gestionar usuarios
- ❌ Acceder a pagos/expensas

#### Acceso a Módulos:

```
❌ expensas
❌ pagos
❌ categorias-expensas
✅ propiedades (solo lectura)
❌ tipo-propiedades
❌ usuarios
✅ usuario (perfil propio)
❌ duenos-propiedades
❌ expensas-servicio
❌ pagos-servicio
❌ tipos-servicio
✅ recursos
❌ reservas
⚠️ reportes (seguridad)
```

---

## 📊 Matriz de Permisos Completa

| Módulo                  | Admin  | Super  | Director | Habitante  | Auxiliar |  Seguridad   |
| ----------------------- | :----: | :----: | :------: | :--------: | :------: | :----------: |
| **expensas**            | ✅ RUD | ✅ RUD |   ✅ R   | 🔒 Propias |    ❌    |      ❌      |
| **pagos**               | ✅ RUD | ✅ RUD |  ✅ RUD  |   ✅ RU    |  ✅ RUD  |      ❌      |
| **categorias-expensas** | ✅ RUD | ✅ RUD |   ✅ R   |     ❌     |    ❌    |      ❌      |
| **propiedades**         | ✅ RUD | ✅ RUD |   ✅ R   | 🔒 Propias |   ✅ R   |     ✅ R     |
| **tipo-propiedades**    | ✅ RUD | ✅ RUD |   ✅ R   |     ❌     |    ❌    |      ❌      |
| **usuarios**            | ✅ RUD | ✅ RUD |   ✅ R   |     ❌     |   ✅ R   |      ❌      |
| **usuario (perfil)**    | ✅ RU  | ✅ RU  |  ✅ RU   |   ✅ RU    |  ✅ RU   |    ✅ RU     |
| **duenos-propiedades**  | ✅ RUD | ✅ RUD |   ✅ R   |     ❌     |    ❌    |      ❌      |
| **expensas-servicio**   | ✅ RUD | ✅ RUD |   ✅ R   |     ❌     |  ✅ RUD  |      ❌      |
| **pagos-servicio**      | ✅ RUD | ✅ RUD |  ✅ RUD  | 🔒 Propios |  ✅ RUD  |      ❌      |
| **tipos-servicio**      | ✅ RUD | ✅ RUD |   ✅ R   |     ❌     |  ✅ RUD  |      ❌      |
| **recursos**            | ✅ RUD | ✅ RUD |   ✅ R   |    ✅ R    |   ✅ R   |     ✅ R     |
| **reservas**            | ✅ RUD | ✅ RUD |  ✅ RUD  |   ✅ RU    |  ✅ RUD  |      ❌      |
| **reportes**            | ✅ RUD | ✅ RUD |  ✅ RUD  | 🔒 Propios |  ✅ RUD  | 🔒 Seguridad |

**Leyenda**:

- ✅ = Acceso completo
- ❌ = Sin acceso
- 🔒 = Acceso restringido (solo propios/específicos)
- R = Read (Lectura)
- U = Update (Actualizar)
- D = Delete (Eliminar)

---

## 🛡️ Protección de Rutas

### Función: `canViewModule()`

```typescript
export const canViewModule = (
  userRoles: UserRole[],
  module: string,
): boolean => {
  // Obtiene el sistema de permisos
  const permissionMap = getPermissionMap(userRoles);

  // Verifica si el usuario tiene acceso
  return permissionMap[module] !== undefined;
};
```

### Cómo Funciona:

1. **Verificación en Navegación**

```typescript
// En LandingPage.tsx
if (!canViewModule(userRoles, item.module)) {
  return null; // No muestra el item en el sidebar
}
```

2. **Verificación en Renderización**

```typescript
// RouteGuard component
if (!canViewModule(userRoles, module)) {
  return <AccessDeniedPage />;  // Muestra página de acceso denegado
}
```

3. **Página de Acceso Denegado**

```
┌─────────────────────────────┐
│   ACCESO DENEGADO           │
├─────────────────────────────┤
│ No tienes permisos para     │
│ acceder a este módulo.      │
│                             │
│  [Volver al Inicio]         │
└─────────────────────────────┘
```

---

## 📋 Mapeo de Permisos

### Admin

```javascript
{
  expensas: 'CRUD',
  pagos: 'CRUD',
  categorias-expensas: 'CRUD',
  propiedades: 'CRUD',
  tipo-propiedades: 'CRUD',
  usuarios: 'CRUD',
  usuario: 'RU',
  duenos-propiedades: 'CRUD',
  expensas-servicio: 'CRUD',
  pagos-servicio: 'CRUD',
  tipos-servicio: 'CRUD',
  recursos: 'CRUD',
  reservas: 'CRUD',
  reportes: 'CRUD'
}
```

### Habitante

```javascript
{
  expensas: 'R_PROPIAS',      // Solo lee propias
  pagos: 'RU_PROPIOS',         // Lee y actualiza propios
  propiedades: 'R_PROPIAS',    // Solo propias
  usuario: 'RU',               // Perfil propio
  recursos: 'R',               // Lee todos
  reservas: 'CRUD_PROPIAS',    // Solo propias
  reportes: 'R_PROPIOS'        // Solo propios
}
```

---

## 🔄 Flujo de Autorización

```
Usuario intenta acceder a ruta
        │
        ▼
¿Token válido?
├─ NO → Redirige a /login
│
└─ SÍ → Descodifica token
        │
        ▼
    Obtiene roles
        │
        ▼
    Verifica canViewModule()
    ├─ SÍ → Renderiza componente
    │
    └─ NO → Muestra AccessDeniedPage
```

---

## 🔐 Logout

```
Usuario hace click en Logout
        │
        ▼
Confirma logout
        │
        ▼
POST /api/Auth/logout
        │
        ▼
localStorage.removeItem('authToken')
        │
        ▼
Redirige a /login
```

---

## 🛠️ Implementación de Protección

### Código Ejemplo: Proteger una Ruta

```typescript
// En LandingPage.tsx
const renderContent = () => {
  const { userRoles } = useUserRole(token);

  // Verifica permisos
  if (!canViewModule(userRoles, 'expensas')) {
    return <AccessDeniedPage />;
  }

  // Renderiza componente protegido
  return <ExpensasContent token={token} />;
};
```

### Código Ejemplo: Proteger Item del Sidebar

```typescript
const renderMenuItem = (item: MenuItem) => {
  // No renderiza si sin permiso
  if (!canViewModule(userRoles, item.module)) {
    return null;
  }

  // Renderiza link si tiene permiso
  return <Link to={item.path}>{item.label}</Link>;
};
```

---

## 📱 Sesión del Usuario

### Información Almacenada

```
localStorage:
├── authToken: "eyJhbGciOiJIUzI1NiIs..."
└── (Otros datos según app)

Token Decodificado:
├── userId: 1
├── userName: "admin@example.com"
├── roles: ["admin"]
└── expiración: 1234567890
```

### Duración de Sesión

- **Sesión**: Mientras navegador esté abierto con token válido
- **Persistencia**: Si cierra navegador, token se mantiene
- **Expiración**: Cuando el JWT Token vence (configurado en backend)
- **Logout Manual**: Eliminación del token + request a backend

---

## ⚙️ Configuración

### Variables de Entorno

```env
VITE_API_BASE_URL=https://localhost:7221/api
```

### Headers de Autenticación

```javascript
fetch(url, {
  method: "GET/POST/PUT/DELETE",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${token}`,
  },
});
```

---

## 🔒 Mejores Prácticas de Seguridad

1. ✅ **Token en localStorage**: Accesible solo por JavaScript (no HttpOnly en este caso)
2. ✅ **CORS**: Configurado en backend para origen específico
3. ✅ **HTTPS**: En producción (no localhost)
4. ✅ **Validación**: Frontend + Backend (backend es la autoridad)
5. ✅ **Expiración**: Token JWT con tiempo de vida limitado
6. ✅ **Logout**: Limpia token localmente + notifica backend

---

## 📚 Referencias

- **[FRONTEND-OVERVIEW.md](01-FRONTEND-OVERVIEW.md)** - Visión general
- **[RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** - Rutas disponibles
- **[ESTRUCTURA-MODULOS.md](03-ESTRUCTURA-MODULOS.md)** - Detalles de módulos
