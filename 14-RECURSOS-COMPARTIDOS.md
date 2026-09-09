# Recursos Compartidos

## Descripción General

Este módulo gestiona los recursos o espacios comunes del condominio que pueden ser utilizados por los residentes mediante reservas, como salones, gimnasios, piscinas, áreas de juego, etc.

---

## Crear Recurso Compartido

### Descripción

Un recurso compartido es una instalación o espacio disponible en el condominio que puede ser utilizado por los residentes. Ejemplos: Salón de eventos, Gimnasio, Piscina, Área infantil, Sala de cine.

### Requisitos previos

- Debes tener rol de Administrador o Personal de Condominio
- Acceso al módulo de Recursos Compartidos

### Pasos para crear un nuevo recurso

1. **Accede al módulo de Recursos**
   - En el menú principal, selecciona "Recursos Compartidos"
   - Busca la opción "Recursos" o "Instalaciones"

2. **Haz clic en "Crear Nuevo Recurso"**
   - Busca el botón "Agregar Recurso" o "Crear +"
   - Se abrirá el formulario de creación

3. **Información básica**
   - **Nombre del Recurso:** Ej: "Salón de Eventos", "Gimnasio", "Piscina"
   - **Tipo de Recurso:** Selecciona el tipo (Salón, Recreación, Deportes, etc.)
   - **Descripción:** Descripción detallada del recurso
   - **Icono:** Imagen representativa (opcional)

4. **Ubicación y detalles**
   - **Ubicación:** Dónde se encuentra en el condominio
   - **Piso/Bloque:** Ubicación específica
   - **Capacidad:** Número máximo de personas
   - **Área:** Tamaño en metros cuadrados (si aplica)

5. **Disponibilidad**
   - **Activo:** Marca para disponibilidad
   - **Horario de funcionamiento:** Horas disponibles
     - Ej: Lunes a viernes 6:00-22:00
     - Sábados y domingos 8:00-20:00
   - **Dias cerrado:** Días que no opera (feriados, mantenimiento)

6. **Configuración de reservas**
   - **Tiempo mínimo de reserva:** Duración mínima (Ej: 1 hora)
   - **Tiempo máximo de reserva:** Duración máxima (Ej: 4 horas)
   - **Cantidad máxima de reservas por usuario:** Límite de reservas simultáneas
   - **Requiere aprobación:** Si debe ser aprobada antes de confirmar

7. **Costos (si aplica)**
   - **Es pagado:** Si los usuarios deben pagar
   - **Tarifa por hora:** Monto por hora de uso
   - **Tarifa por evento:** Tarifa fija para eventos
   - **Descuentos:** Para propietarios, inquilinos, etc.

8. **Contacto y responsable**
   - **Responsable:** Persona a cargo del mantenimiento
   - **Teléfono de contacto:** Número de emergencia
   - **Email:** Para consultas sobre el recurso

9. **Normas de uso**
   - Agregue las reglas principales (texto o enlace)
   - Depósito requerido (si aplica)

10. **Guardar el recurso**
    - Haz clic en "Guardar" o "Crear"
    - El recurso estará disponible para reservas

### Editar un recurso

1. En la lista de recursos, busca el que deseas editar
2. Haz clic en "Editar"
3. Modifica los campos necesarios
4. Guarda cambios

### Deshabilitar temporalmente un recurso

1. Abre el recurso
2. Haz clic en "Desactivar" o desmarca "Activo"
3. El recurso no aparecerá para nuevas reservas

### Ejemplos de recursos compartidos

| Recurso          | Tipo       | Capacidad   | Tarifa            |
| ---------------- | ---------- | ----------- | ----------------- |
| Salón de Eventos | Social     | 80 personas | $50 por hora      |
| Gimnasio         | Deportes   | 20 personas | Incluido en cuota |
| Piscina          | Recreación | 50 personas | Incluido en cuota |
| Cancha de tenis  | Deportes   | 4 personas  | Incluido en cuota |
| Sala de cine     | Social     | 40 personas | $30 por evento    |
| Área infantil    | Recreación | 15 niños    | Incluido en cuota |

---

## Reservar Recurso Compartido

### Descripción

Las reservas permiten a los residentes solicitar usar un recurso compartido en una fecha y hora específica. El administrador puede aprobar o rechazar la solicitud.

### Requisitos previos

- Debe existir al menos un Recurso Compartido disponible
- Debes estar registrado como residente en el sistema
- El recurso debe estar activo y disponible

### Pasos para hacer una reserva

1. **Accede al módulo de Recursos Compartidos**
   - En el menú principal, selecciona "Recursos Compartidos"
   - Verás lista de recursos disponibles

2. **Busca el recurso a reservar**
   - Filtra por tipo de recurso
   - Lee descripción y disponibilidad
   - Revisa horarios y normas de uso

3. **Haz clic en "Reservar" o "Solicitar Reserva"**
   - Se abrirá el formulario de reserva
   - Verifica que el recurso sea el correcto

4. **Selecciona fecha y hora**
   - **Fecha de la reserva:** Elige una fecha disponible
   - El calendario mostrará fechas bloqueadas
   - **Hora de inicio:** Selecciona hora inicial
   - **Hora de fin:** Selecciona hora final
   - Sistema mostrará duración total

5. **Ingresa detalles de la reserva**
   - **Nombre del responsable:** Tu nombre o quien usará el recurso
   - **Número de personas:** Cantidad de asistentes esperados
   - **Propósito:** Razón de la reserva (Cumpleaños, reunión, etc.)
   - **Descripción adicional:** Detalles especiales

6. **Solicitudes especiales**
   - **¿Requiere mesas?:** Si necesita mobiliario especial
   - **¿Requiere sillas?:** Cantidad de asientos
   - **Otras solicitudes:** Tableros, equipos audiovisuales, etc.

7. **Revisar términos**
   - Lee las normas de uso del recurso
   - Acepta términos y condiciones
   - Acepta política de cancelación

8. **Costo de la reserva (si aplica)**
   - Sistema muestra monto a pagar
   - Puede pagarse al hacer reserva o al usar

9. **Enviar reserva**
   - Haz clic en "Solicitar Reserva" o "Confirmar"
   - Recibirás confirmación en pantalla
   - Se enviará email con detalles

10. **Esperar aprobación (si aplica)**
    - Si requiere aprobación, estado es "Pendiente"
    - Recibirás notificación cuando sea aprobada
    - Si es negada, recibirás razón de rechazo

### Estados de una reserva

| Estado        | Descripción           | Acción                             |
| ------------- | --------------------- | ---------------------------------- |
| Pendiente     | Aguardando aprobación | Esperar o contactar administración |
| Aprobada      | Confirmada para usar  | Presentarse a la hora acordada     |
| Cancelada     | Rechazada             | Hacer nueva reserva si deseas      |
| Realizada     | Ya fue utilizada      | Reserva completada                 |
| No presentado | Usuario no asistió    | Sin acción                         |

### Ver mis reservas

1. En "Mis Reservas" verás todas tus solicitudes
2. Filtras por estado (Pendientes, Aprobadas, Pasadas)
3. Puedes ver detalles de cada reserva
4. Opción para cancelar si aplica

### Cancelar una reserva

1. Busca la reserva en "Mis Reservas"
2. Haz clic en "Cancelar Reserva" (solo si está permitido)
3. Confirma la cancelación
4. Recibirás confirmación

### Política de cancelaciones

- **Con 24+ horas:** Cancelación sin costo
- **Con 12-24 horas:** Puede haber cargo reducido
- **Con menos de 12 horas:** Cargo completo de la reserva
- **No presentarse:** Cargo completo de la reserva

### Extender una reserva

1. Si necesitas más tiempo, busca tu reserva
2. Verifica disponibilidad posterior
3. Haz clic en "Extender Reserva"
4. Confirma nueva hora de fin
5. Recalcula costo si aplica

### Modificar una reserva

1. Haz clic en "Editar" en tu reserva pendiente
2. Puedes cambiar:
   - Fecha (si el sistema permite)
   - Hora (si está disponible)
   - Cantidad de personas
   - Solicitudes especiales

3. Confirma cambios

### Ver disponibilidad

1. En la página del recurso, verás calendario
2. Fechas verdes = disponible
3. Fechas rojas = ocupado
4. Puedes ver reservas de otros (sin detalles de usuario)

### Recordatorios de reserva

- 24 horas antes: Email recordatorio
- 1 hora antes: Notificación en sistema
- Presenta tu ID o reserva en la entrada

### Retroalimentación post-reserva

Después de usar el recurso:

1. El sistema solicita calificación
2. Evalúa estado del recurso
3. Comenta tu experiencia
4. Sugiere mejoras

---

## Gestión de Reservas (Administrador)

### Ver todas las reservas

1. En "Gestión de Reservas" verás todas las solicitudes
2. Filtra por:
   - Recurso
   - Fecha
   - Estado
   - Usuario

### Aprobar una reserva

1. Busca reserva pendiente
2. Haz clic en "Aprobar"
3. Se notifica al usuario
4. Reserva se confirma

### Rechazar una reserva

1. Selecciona reserva a rechazar
2. Haz clic en "Rechazar"
3. Ingresa razón (opcional)
4. Usuario recibe notificación

### Generar reportes de uso

1. Selecciona "Reportes de Recursos"
2. Elige período y recurso
3. Visualiza:
   - Tasa de ocupación
   - Usuarios más frecuentes
   - Horarios de mayor uso

---

[← Volver al Manual de Usuario](Manual_De_Usuario.md)
