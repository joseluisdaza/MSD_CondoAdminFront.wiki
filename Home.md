# 🏠 CondoAdmin Frontend - Wiki Documentación

¡Bienvenido a la wiki de documentación del frontend CondoAdmin!

Esta wiki contiene toda la información sobre las rutas, navegación, módulos y sistema de permisos del frontend.

---

## 📚 Índice Principal de Documentación

### � Documentación de Usuario

📘 **[Manual de Usuario - MSD Condominio Admin](Manual_De_Usuario.md)** ⭐ **PARA USUARIOS FINALES**

Guía completa para los usuarios del sistema con procedimientos paso a paso:

- **[Autenticación](10-AUTENTICACION.md)** - Login y Logout
- **[Configuración de Usuario](11-CONFIGURACION-USUARIO.md)** - Gestión de perfil
- **[Gestión de Propiedades](12-PROPIEDADES.md)** - Crear y asignar propiedades
- **[Gestión de Expensas](13-EXPENSAS.md)** - Crear expensas y procesar pagos
- **[Recursos Compartidos](14-RECURSOS-COMPARTIDOS.md)** - Crear y reservar recursos
- **[Reportes](15-REPORTES.md)** - Generar reportes del sistema

---

### 📖 Documentos Técnicos - Arquitectura del Frontend

1. **[01-FRONTEND-OVERVIEW.md](01-FRONTEND-OVERVIEW.md)**
   - Overview general del frontend
   - Stack tecnológico
   - Arquitectura general
   - Flujo de autenticación
   - Estructura del proyecto

2. **[02-RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** ⭐ **COMIENZA AQUÍ**
   - Mapa completo de rutas
   - Estructura del sidebar
   - Detalles de cada ruta
   - Flujos de navegación comunes
   - Protección de rutas

3. **[03-ESTRUCTURA-MODULOS.md](03-ESTRUCTURA-MODULOS.md)**
   - Descripción detallada de los 6 módulos principales
   - Funcionalidades de cada módulo
   - Campos de datos
   - Relaciones entre módulos
   - Matriz comparativa

4. **[04-SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)**
   - Sistema de autenticación JWT
   - 6 roles del sistema
   - Matriz de permisos completa
   - Protección de rutas
   - Flujo de logout

5. **[05-FLUJO-NAVEGACION.md](05-FLUJO-NAVEGACION.md)**
   - Diagramas de flujo de navegación
   - Flujos por módulo
   - Manejo de errores
   - Ciclo de vida de componentes
   - Estados globales vs locales

6. **[06-MAPA-VISUAL-NAVEGACION.md](06-MAPA-VISUAL-NAVEGACION.md)**
   - Vista general interactiva
   - Árbol de navegación completo
   - Ciclos comunes
   - Matriz de acceso por rol
   - Flujos por tipo de usuario

7. **[07-API-ENDPOINTS.md](07-API-ENDPOINTS.md)**
   - Configuración de API
   - Endpoints por módulo
   - Códigos HTTP
   - Manejo de errores
   - Paginación y rate limiting

---

## 🎯 Cómo Usar Esta Wiki

### Para Nuevos Desarrolladores

1. Lee **[01-FRONTEND-OVERVIEW.md](01-FRONTEND-OVERVIEW.md)** para entender la arquitectura
2. Revisa **[02-RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** para conocer las rutas
3. Consulta **[04-SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)** para entender permisos

### Para Agregar Nuevas Rutas

1. Revisa **[02-RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** para ver el patrón
2. Consulta **[03-ESTRUCTURA-MODULOS.md](03-ESTRUCTURA-MODULOS.md)** para contexto del módulo
3. Verifica permisos en **[04-SISTEMA-ROLES-PERMISOS.md](04-SISTEMA-ROLES-PERMISOS.md)**

### Para Entender un Flujo Específico

1. Busca el módulo en **[03-ESTRUCTURA-MODULOS.md](03-ESTRUCTURA-MODULOS.md)**
2. Ve a **[05-FLUJO-NAVEGACION.md](05-FLUJO-NAVEGACION.md)** para ver el diagrama
3. Revisa **[02-RUTAS-Y-NAVEGACION.md](02-RUTAS-Y-NAVEGACION.md)** para detalles de rutas

---

## 🎥 Videos de Demostración

### 📹 Tutoriales en Video del Sistema CondoAdmin

Estos videos te guiarán paso a paso a través de las funcionalidades principales del sistema.

#### **00 - Demostración General del Sistema**

[▶ Ver video](https://youtu.be/U72IiUEXyoo) - Introducción general y vista general del sistema

---

### 👤 Autenticación y Configuración

#### **01 - Login y Logout**

[▶ Ver video](https://youtu.be/pgkut6u8Y8g) - Cómo iniciar sesión y cerrar sesión en el sistema

#### **02 - Configuración de Usuario**

[▶ Ver video](https://youtu.be/tJnxTu-n5Ws) - Editar perfil personal y datos de usuario

---

### 🏠 Gestión de Propiedades

#### **03 - Creación de un Tipo de Propiedad**

[▶ Ver video](https://youtu.be/ql2WRUOp6qQ) - Cómo crear tipos de propiedades (Departamento, Casa, etc.)

#### **04 - Creación de una Propiedad**

[▶ Ver video](https://youtu.be/J5-mF-k9fYQ) - Cómo crear una nueva propiedad en el sistema

#### **05 - Asignación de Propiedad a Usuario**

[▶ Ver video](https://youtu.be/Vx7YCY52G_o) - Cómo asignar una propiedad a un usuario/propietario

---

### 📊 Gestión de Expensas y Pagos

#### **06 - Creación de Categoría de Expensa**

[▶ Ver video](https://youtu.be/BVRbyGUlJfk) - Cómo crear nuevas categorías de gastos

#### **07 - Creación de Expensa**

[▶ Ver video](https://youtu.be/-wErZIb30ag) - Cómo crear una nueva expensa sobre una propiedad

#### **08 - Pago de Expensa (Cuenta Admin)**

[▶ Ver video](https://youtu.be/Sx-JQ7TTMFc) - Cómo registrar un pago desde cuenta administrador

#### **09 - Pago de Expensa (Cuenta Habitante)**

[▶ Ver video](https://youtu.be/SRjfM3IpLfk) - Cómo registrar un pago desde cuenta de habitante

---

### 🏋️ Gestión de Recursos

#### **10 - Creación de Tipo de Recurso Compartido**

[▶ Ver video](https://youtu.be/BD3DOHjVOhk) - Cómo crear nuevos tipos de recursos (Salón, Cancha, etc.)

#### **11 - Reserva de Recurso Compartido**

[▶ Ver video](https://youtu.be/WkvQ4bQxS74) - Cómo hacer una reserva de recursos

---

### 📈 Reportes

#### **12 - Ejecución de Reporte**

[▶ Ver video](https://youtu.be/0SalZWqEVyo) - Cómo generar y ejecutar reportes del sistema

---

## 🗺️ Mapa Rápido de Rutas

```
/ (Dashboard)
├── /expensas → Gestión de expensas
├── /pagos → Pagos de expensas
├── /categorias-expensas → Categorías
├── /propiedades → Listado de propiedades
├── /tipo-propiedades → Tipos de propiedad
├── /usuario → Perfil personal
├── /usuarios → Gestión de usuarios
├── /roles → Gestión de roles
├── /duenos-propiedades → Propietarios
├── /expensas-servicio → Expensas de servicio
├── /pagos-servicio → Pagos de servicio
├── /tipos-servicio → Tipos de servicio
├── /recursos → Recursos compartidos
├── /reservas → Reservas
└── /reportes → Reportes
```

---

## 👥 Roles Disponibles

| Rol          | Nivel | Acceso                           |
| ------------ | ----- | -------------------------------- |
| 🔴 Super     | 5/5   | Total (todos los módulos)        |
| 🟠 Admin     | 4/5   | Casi todos, sin gestión de roles |
| 🟡 Director  | 3/5   | Reportes y lecturas principales  |
| 🟢 Auxiliar  | 2/5   | Servicios y pagos                |
| 🔵 Habitante | 1/5   | Datos propios + reservas         |
| ⚫ Seguridad | 1/5   | Propiedades + seguridad          |

---

## 🔐 Módulos Principales

### 📊 Expensas

- Gestión de expensas del condominio
- Registro de pagos
- Categorización

### 🏠 Propiedades

- Catálogo de propiedades
- Tipos y detalles
- Asignación de propietarios

### 👥 Usuarios

- Gestión de usuarios
- Roles y permisos
- Perfiles personales

### 🏢 Servicios

- Servicios (agua, luz, gas, etc.)
- Expensas de servicio
- Pagos de servicio

### 🏋️ Recursos

- Recursos compartidos
- Sistema de reservas

### 📈 Reportes

- Generación de reportes
- Exportación de datos
- Análisis financiero

---

## 🛠️ Stack Tecnológico

- **Framework**: React 18
- **Lenguaje**: TypeScript
- **Router**: React Router v6
- **Build**: Vite
- **API**: REST (.NET Backend)
- **Autenticación**: JWT Token

---

## 📞 Soporte y Referencias

- **Backend**: Ver documentación del backend en [MSD_CondoAdminBE](https://github.com/joseluisdaza/MSD_CondoAdminBE)
- **Frontend**: Este proyecto en [MSD_CondoAdminFront](https://github.com/joseluisdaza/MSD_CondoAdminFront)

---

## 📝 Actualizaciones Recientes

- ✅ Documentación de rutas completada
- ✅ Matriz de permisos creada
- ✅ Diagramas de flujo añadidos
- ✅ Ejemplos de módulos documentados

---

**Última actualización**: Julio 2025
