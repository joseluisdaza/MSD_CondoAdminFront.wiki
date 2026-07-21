# 🏠 CondoAdmin Frontend - Wiki Documentación

¡Bienvenido a la wiki de documentación del frontend CondoAdmin!

Esta wiki contiene toda la información sobre las rutas, navegación, módulos y sistema de permisos del frontend.

---

## 📚 Índice Principal de Documentación

### 📖 Documentos Disponibles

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
