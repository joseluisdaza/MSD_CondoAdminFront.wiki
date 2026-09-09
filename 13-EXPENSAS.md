# Gestión de Expensas

## Descripción General

Este módulo gestiona las expensas del condominio, incluyendo la creación de categorías de expensas, registro de nuevas expensas y procesamiento de pagos.

---

## Crear Categoría de Expensa

### Descripción

Las categorías de expensas son clasificaciones que permiten organizar los diferentes tipos de gastos del condominio (Ej: Mantenimiento, Servicios, Reparaciones, Seguros, etc.).

### Requisitos previos

- Debes tener rol de Administrador o Personal de Condominio
- Acceso al módulo de Configuración de Expensas

### Pasos para crear una nueva categoría

1. **Accede al módulo de Expensas**
   - En el menú principal, selecciona "Expensas"
   - Busca la opción "Categorías" o "Configuración de Expensas"

2. **Haz clic en "Crear Nueva Categoría"**
   - Busca el botón "Agregar Categoría" o "Crear +"
   - Se abrirá un formulario

3. **Completa los campos requeridos**
   - **Nombre de la Categoría:** Ej: "Mantenimiento", "Servicios Públicos", "Seguros"
   - **Descripción:** Breve descripción del tipo de gasto
   - **Icono:** Selecciona un icono representativo (opcional)
   - **Código:** Código único para la categoría (Ej: "MANT", "UTIL")

4. **Configuración adicional**
   - **Es Variable:** Marca si el monto varía mensualmente
   - **Es Obligatoria:** Si todos deben pagar esta expensa
   - **Aplica a todas las propiedades:** Selecciona si es general o específica
   - **Activa:** Marca para disponibilidad

5. **Guardar la categoría**
   - Haz clic en "Guardar" o "Crear"
   - La categoría estará disponible para crear expensas

### Editar una categoría

1. En la lista de categorías, busca la que deseas editar
2. Haz clic en "Editar"
3. Modifica los campos necesarios
4. Guarda los cambios

### Ejemplos de categorías comunes

| Categoría             | Descripción                          | Obligatoria |
| --------------------- | ------------------------------------ | ----------- |
| Mantenimiento         | Reparaciones y mantenimiento general | Sí          |
| Servicios Públicos    | Agua, luz, gas, internet             | Sí          |
| Seguros               | Pólizas de seguros                   | Sí          |
| Personal de Servicios | Portería, limpieza, jardinería       | Sí          |
| Actividades           | Eventos y entretenimiento            | No          |
| Reparaciones Mayores  | Trabajos de renovación               | No          |

---

## Crear Expensa

### Descripción

Una expensa es un gasto específico que se carga a una o varias propiedades. Las expensas pueden ser mensuales (ordinarias) o puntuales (extraordinarias).

### Requisitos previos

- Debe existir al menos una Categoría de Expensa
- Deben existir propiedades registradas
- Debes tener rol de Administrador o Personal de Condominio

### Pasos para crear una nueva expensa

1. **Accede al módulo de Expensas**
   - En el menú principal, selecciona "Expensas"
   - Busca "Nueva Expensa" o "Crear Expensa"

2. **Haz clic en "Crear Nueva Expensa"**
   - Se abrirá el formulario de creación
   - Sigue paso a paso cada sección

3. **Información básica**
   - **Tipo de Expensa:** Selecciona Ordinaria o Extraordinaria
   - **Categoría:** Elige de las categorías disponibles
   - **Descripción:** Descripción detallada del gasto
   - **Fecha:** Fecha de la expensa o período

4. **Configuración de monto**
   - **Monto Total:** Monto total del gasto
   - **Distribución:**
     - **Por propiedad:** Mismo monto para todas
     - **Por porcentaje:** Según participación de cada propiedad
     - **Manual:** Define monto individual para cada propiedad

5. **Seleccionar propiedades afectadas**
   - **Todas las propiedades:** Aplica a todas
   - **Propiedades específicas:** Selecciona cuáles se afectan
   - Verifica el desglose del monto por propiedad

6. **Términos de pago**
   - **Fecha de vencimiento:** Cuándo vence el pago
   - **Periodo de pago:** Permite pagos parciales si aplica
   - **Permite atrasos:** Configura política de atrasos

7. **Notas y documentación**
   - **Concepto:** Detalle adicional del gasto
   - **Referencia/Factura:** Número de documento
   - **Archivo adjunto:** Sube recibos o facturas (opcional)

8. **Revisar y confirmar**
   - Sistema mostrará resumen de:
     - Monto total
     - Propiedades afectadas
     - Monto por propiedad
   - Verifica que todo sea correcto

9. **Crear la expensa**
   - Haz clic en "Guardar" o "Crear Expensa"
   - El sistema notificará a los propietarios
   - La expensa aparecerá en sus estados de cuenta

### Tipo de expensas

#### Expensa Ordinaria

- Gasto mensual recurrente (servicios, mantenimiento)
- Se cobra automáticamente cada mes
- Ejemplo: Cuota de mantenimiento

#### Expensa Extraordinaria

- Gasto puntual no recurrente
- Se cobra una única vez
- Ejemplo: Reparación de ascensor, pintura general

### Editar una expensa

1. En el listado de expensas, busca la expensa a editar
2. Haz clic en "Editar" (solo si no ha sido pagada)
3. Modifica los campos necesarios
4. Guarda cambios

> **Nota:** Las expensas pagadas generalmente no pueden ser editadas por razones de auditoría.

### Eliminar una expensa

1. Busca la expensa en el listado
2. Haz clic en "Eliminar" (solo si no ha sido pagada)
3. Confirma la eliminación
4. La expensa será removida del sistema

---

## Pago de Expensa

### Descripción

El pago de expensa es el proceso mediante el cual los usuarios/propietarios registran el pago de sus expensas, ya sea total o parcialmente.

### Requisitos previos

- La expensa debe estar creada
- El usuario debe tener la propiedad asignada
- El usuario debe tener acceso a su estado de cuenta

### Pasos para registrar un pago de expensa

1. **Accede a tu estado de cuenta**
   - Busca "Mi Estado de Cuenta" o "Mis Expensas"
   - Verás todas las expensas pendientes y pagadas

2. **Identifica la expensa a pagar**
   - Busca la expensa en la lista de pendientes
   - Verifica:
     - Descripción de la expensa
     - Monto adeudado
     - Fecha de vencimiento
     - Si hay atrasos

3. **Haz clic en "Pagar" o "Realizar Pago"**
   - Se abrirá el formulario de pago

4. **Selecciona método de pago**
   - **Transferencia bancaria:** Transferencia directa
   - **Tarjeta de crédito/débito:** Pago con tarjeta
   - **Efectivo:** Pago en oficina (si aplica)
   - **Cheque:** Pago con cheque (si aplica)

5. **Ingresa detalles del pago**
   - **Monto a pagar:**
     - Pago total: Monto completo
     - Pago parcial: Solo parte del monto
   - **Fecha de pago:** Cuándo efectúas el pago
   - **Referencia:** Número de transacción o cheque

6. **Referencia bancaria (si aplica)**
   - **Número de referencia:** Número de transacción
   - **Banco:** Banco desde donde se envía
   - **Fecha de transferencia:** Cuándo se hizo

7. **Notas adicionales**
   - Puedes agregar notas sobre el pago
   - Adjuntar comprobante de pago (opcional pero recomendado)

8. **Revisar información**
   - Verifica que todos los datos sean correctos
   - Revisa el monto total a pagar
   - Confirma método de pago

9. **Confirmar pago**
   - Haz clic en "Confirmar Pago" o "Enviar"
   - Recibirás confirmación en pantalla
   - Se enviará recibo por email

### Pago desde la administración

#### Registrar pago de un usuario

1. **Accede al módulo de Expensas**
   - Selecciona "Pagos" o "Registrar Pago"

2. **Busca la propiedad o usuario**
   - Filtra por propiedad o propietario

3. **Identifica las expensas pendientes**
   - Verás lista de expensas no pagadas

4. **Registra el pago manualmente**
   - Ingresa monto recibido
   - Selecciona qué expensas paga
   - Ingresa método de pago

5. **Genera recibo**
   - El sistema genera automáticamente
   - Puede ser enviado al usuario

### Estados de pago

| Estado              | Descripción          | Acción                                 |
| ------------------- | -------------------- | -------------------------------------- |
| Pendiente           | No ha sido pagada    | Esperar pago o enviar recordatorio     |
| Pagada Parcialmente | Pagada solo en parte | Aguardar resto o registrar nueva cuota |
| Pagada              | Completamente pagada | Ninguna acción necesaria               |
| Atrasada            | Vencida sin pagar    | Enviar notificación de atraso          |
| Cancelada           | Anulada              | No aplica cobro                        |

### Recordatorios de pago

1. **Automáticos:**
   - Sistema envía email días antes del vencimiento
   - Recordatorios adicionales después del vencimiento

2. **Manuales:**
   - Busca la expensa en el listado
   - Haz clic en "Enviar Recordatorio"
   - Personaliza el mensaje si aplica
   - Envía al usuario

### Reportes de pagos

- Accede a "Reportes" > "Pagos de Expensas"
- Filtra por período, propiedad o categoría
- Exporta datos para auditoría

---

## Gestión de Atrasos y Mora

### Ver expensas atrasadas

1. En el listado de expensas, filtra por "Atrasadas"
2. Verás lista de expensas vencidas sin pagar
3. Identifica usuario y monto adeudado

### Calcular intereses por atraso

1. El sistema calcula automáticamente según política
2. Se agrega a la deuda del usuario
3. Aparece en el estado de cuenta

### Enviar notificaciones de atraso

1. Selecciona la expensa atrasada
2. Haz clic en "Notificar Atraso" o "Enviar Recordatorio"
3. El sistema notifica al usuario
4. Se registra en el historial

---

[← Volver al Manual de Usuario](Manual_De_Usuario.md)
