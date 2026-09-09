# Gestión de Propiedades

## Descripción General

Este módulo gestiona todos los aspectos relacionados con las propiedades del condominio, incluyendo la definición de tipos de propiedades, registro de nuevas propiedades y asignación a usuarios.

---

## Crear Tipo de Propiedad

### Descripción

Los tipos de propiedad definen categorías o clasificaciones (ej: Apartamento, Casa, Local comercial, Estacionamiento) que sirven para organizar y clasificar las propiedades del condominio.

### Requisitos previos

- Debes tener rol de Administrador
- Acceso a la sección de Configuración de Propiedades

### Pasos para crear un nuevo tipo de propiedad

1. **Accede al módulo de Propiedades**
   - En el menú principal, selecciona "Propiedades"
   - Busca la opción "Tipos de Propiedad" o "Configuración"

2. **Haz clic en "Crear Nuevo Tipo"**
   - Busca el botón "Agregar Tipo" o "Crear +"
   - Se abrirá un formulario para crear el nuevo tipo

3. **Completa los campos requeridos**
   - **Nombre del Tipo:** Ej: "Apartamento", "Estacionamiento", "Local Comercial"
   - **Descripción:** Breve descripción del tipo de propiedad
   - **Icono o Categoría:** Selecciona un icono representativo (opcional)
   - **Activo:** Marca el checkbox para que el tipo esté disponible

4. **Configuración adicional (opcional)**
   - **Área mínima/máxima:** Define rangos de área si aplica
   - **Requiere depósito especial:** Activa si este tipo requiere depósito adicional
   - **Capacidad:** Número máximo de residentes permitidos

5. **Guardar el tipo**
   - Haz clic en "Guardar" o "Crear"
   - El sistema confirmará la creación del nuevo tipo
   - Ahora puedes usarlo al crear nuevas propiedades

### Editar un tipo existente

1. En la lista de tipos, busca el tipo que deseas editar
2. Haz clic en el icono de "Editar" (lápiz)
3. Modifica los campos necesarios
4. Haz clic en "Guardar cambios"

### Eliminar un tipo

1. Selecciona el tipo a eliminar
2. Haz clic en el icono de "Eliminar" (basura)
3. Confirma la eliminación
4. Si el tipo está en uso, se mostrará un error

---

## Crear Propiedad

### Descripción

Una propiedad es una unidad específica del condominio (como un apartamento, casa o local) que será asignada a usuarios. Cada propiedad tiene información detallada y puede estar vinculada a múltiples usuarios.

### Requisitos previos

- Debe existir al menos un Tipo de Propiedad
- Debes tener rol de Administrador o Personal de Condominio

### Pasos para crear una nueva propiedad

1. **Accede al módulo de Propiedades**
   - En el menú principal, selecciona "Propiedades"
   - Busca la sección "Todas las Propiedades" o "Inventario de Propiedades"

2. **Haz clic en "Crear Nueva Propiedad"**
   - Busca el botón "Agregar Propiedad" o "Crear +"
   - Se abrirá el formulario de creación de propiedad

3. **Completa información básica**
   - **Tipo de Propiedad:** Selecciona del dropdown (Apartamento, Casa, etc.)
   - **Identificación:** Número único de la propiedad (Ej: "101", "A-202", "Local-1")
   - **Nombre/Descripción:** Nombre descriptivo (Ej: "Apartamento 101 - Bloque A")

4. **Ingresa detalles de ubicación**
   - **Bloque/Edificio:** A qué bloque pertenece
   - **Piso:** Número de piso
   - **Unidad:** Número de unidad dentro del piso
   - **Dirección:** Dirección completa

5. **Proporciona información física**
   - **Área:** Área en metros cuadrados
   - **Número de habitaciones:** Cantidad de cuartos
   - **Número de baños:** Cantidad de baños
   - **Descripción física:** Características adicionales

6. **Configuración de cuotas**
   - **Cuota base mensual:** Monto de la cuota ordinaria
   - **Porcentaje de participación:** Porcentaje de gastos comunes
   - **Persona de contacto:** Nombre del propietario o responsable
   - **Teléfono de contacto:** Número de contacto

7. **Estado de la propiedad**
   - **Ocupada/Desocupada:** Estado actual
   - **En venta/Alquilada:** Disponibilidad
   - **Activa:** Marca para que esté disponible en el sistema

8. **Guardar la propiedad**
   - Haz clic en "Guardar" o "Crear"
   - El sistema asignará un ID único a la propiedad
   - Recibirás confirmación de la creación exitosa

### Editar una propiedad existente

1. Busca la propiedad en el listado
2. Haz clic en "Editar" o en el nombre de la propiedad
3. Modifica los campos necesarios
4. Haz clic en "Guardar cambios"

### Ver detalles de una propiedad

1. Haz clic en el nombre o código de la propiedad
2. Se mostrará:
   - Información completa de la propiedad
   - Usuarios asignados
   - Historial de expensas
   - Estado de pagos

---

## Asignar Propiedad a Usuario

### Descripción

La asignación de propiedades a usuarios vincula un usuario con una propiedad específica. Un usuario puede tener múltiples propiedades asignadas, y una propiedad puede tener múltiples usuarios (propietarios, inquilinos, etc.).

### Requisitos previos

- La propiedad debe estar creada
- El usuario debe estar registrado en el sistema
- Debes tener permisos de Administrador

### Pasos para asignar una propiedad a un usuario

#### Método 1: Desde la propiedad

1. **Abre la propiedad**
   - En "Propiedades", busca y haz clic en la propiedad a asignar
   - Se abrirá la vista detallada

2. **Busca la sección "Usuarios Asignados" o "Residentes"**
   - Encuentra el botón "Agregar Usuario" o "Asignar Usuario"

3. **Selecciona el usuario**
   - Abre el dropdown o búsqueda
   - Escribe el nombre o email del usuario
   - Selecciona el usuario de la lista

4. **Define el tipo de asignación**
   - **Rol:** Propietario, Inquilino, Inquilino Temporal, etc.
   - **Fecha de inicio:** Cuándo comienza la asignación
   - **Fecha de fin:** Cuándo termina (dejar vacío si es indefinida)

5. **Configuración de notificaciones**
   - **Notificar al usuario:** Enviar email de notificación
   - **Compartir información:** Información de acceso

6. **Guardar la asignación**
   - Haz clic en "Asignar" o "Guardar"
   - El usuario será vinculado a la propiedad

#### Método 2: Desde el usuario

1. **Accede al módulo de Usuarios**
   - En el menú, selecciona "Usuarios" o "Residentes"

2. **Busca y abre el usuario**
   - Encuentra el usuario a asignar
   - Haz clic para abrir su perfil

3. **Busca la sección "Propiedades del Usuario"**
   - Encuentra el botón "Agregar Propiedad"

4. **Selecciona la propiedad**
   - Abre el dropdown o búsqueda
   - Selecciona la propiedad a asignar
   - Define el rol y fechas (igual que en Método 1)

5. **Guardar**
   - Haz clic en "Asignar" o "Guardar"

### Editar una asignación

1. En la lista de usuarios asignados, busca la asignación
2. Haz clic en "Editar" o el nombre del usuario
3. Modifica fechas, rol u otros detalles
4. Guardar cambios

### Remover una asignación

1. Busca la asignación en la lista
2. Haz clic en "Eliminar" o el icono de basura
3. Confirma la eliminación
4. La propiedad será removida del usuario

### Ver propiedades de un usuario

1. Accede al perfil del usuario
2. En la sección "Mis Propiedades" verá todas las propiedades asignadas
3. Puede ver detalles, expensas y estados de pago

---

## Gestión de Propiedades - Operaciones Comunes

### Buscar una propiedad

1. Usa la barra de búsqueda principal
2. Busca por:
   - Número/código de propiedad
   - Nombre o descripción
   - Nombre del propietario
   - Ubicación/bloque

### Filtrar propiedades

1. En la lista de propiedades, busca las opciones de filtro
2. Puedes filtrar por:
   - Tipo de propiedad
   - Estado (Ocupada/Desocupada)
   - Bloque o ubicación
   - Estado de pagos

### Exportar información

1. Selecciona las propiedades
2. Busca la opción "Exportar" o "Descargar"
3. Elige formato (Excel, PDF)
4. Descarga el archivo

---

[← Volver al Manual de Usuario](Manual_De_Usuario.md)
