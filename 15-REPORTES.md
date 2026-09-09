# Reportes

## Descripción General

El módulo de Reportes proporciona herramientas para generar, visualizar y exportar informes sobre diferentes aspectos del condominio, tales como finanzas, ocupación de propiedades, expensas pagadas, reservas de recursos y más.

---

## Acceso al Módulo de Reportes

### Encontrar reportes

1. **En el menú principal**, busca "Reportes" o "Informes"
2. Verás categorías de reportes disponibles
3. Selecciona el tipo de reporte deseado

### Categorías de reportes disponibles

- **Reportes Financieros:** Ingresos, expensas, estado de cuentas
- **Reportes de Propiedades:** Inventario, ocupación, asignaciones
- **Reportes de Expensas:** Desglose, morosos, pagos
- **Reportes de Recursos:** Uso, reservas, ocupación
- **Reportes de Usuarios:** Residentes activos, permisos
- **Reportes Operacionales:** Diversos análisis del condominio

---

## Ejecución de Reportes

### Procedimiento general para ejecutar un reporte

1. **Selecciona el tipo de reporte**
   - Elige de las categorías disponibles
   - Se abrirá la interfaz de configuración del reporte

2. **Configura parámetros (filtros)**
   - **Período:** Fechas de inicio y fin
   - **Propiedades:** Todas o específicas
   - **Categorías:** Si aplica, filtra por categoría
   - **Estados:** Filtras por estado (Pagado, Pendiente, etc.)
   - **Usuarios:** Si es necesario, selecciona específicos

3. **Elige columnas a mostrar**
   - Muchos reportes permiten seleccionar qué información mostrar
   - Personaliza según tu necesidad
   - Deselecciona información innecesaria

4. **Configura formato de salida**
   - **Vista previa:** Visualiza en pantalla
   - **PDF:** Descarga en formato PDF
   - **Excel:** Descarga en formato Excel (.xlsx)
   - **CSV:** Formato de valores separados por comas

5. **Opciones de presentación**
   - **Gráficos:** Activa visualización de gráficos
   - **Totales:** Incluye sumatoria de datos
   - **Promedio:** Calcula promedios automáticamente
   - **Subtotales por grupo:** Agrupa y subtotaliza

6. **Generar reporte**
   - Haz clic en "Generar Reporte" o "Ejecutar"
   - El sistema procesa y muestra los resultados
   - Espera a que cargue completamente

7. **Visualizar resultados**
   - Los datos se muestran en tabla interactiva
   - Puedes ordenar haciendo clic en encabezados
   - Busca dentro del reporte usando la barra de búsqueda

8. **Descargar o exportar**
   - Botón "Descargar" para exportar
   - Elige formato (PDF, Excel, etc.)
   - Selecciona si deseas incluir gráficos
   - El archivo se descarga a tu computadora

---

## Tipos de Reportes Disponibles

### Reportes Financieros

#### Resumen Financiero del Condominio

**Descripción:** Visión general de ingresos y gastos del condominio

**Parámetros:**

- Período (mes, trimestre, año)
- Incluir/excluir categorías específicas

**Información incluida:**

- Ingresos totales de expensas
- Desglose de gastos por categoría
- Diferencia (ganancia/pérdida)
- Gráficos de tendencia

**Uso:** Presentar a asambleas, auditoría financiera

#### Estado de Cuentas

**Descripción:** Deuda o crédito de cada propiedad

**Parámetros:**

- Filtrar por bloque o zona
- Incluir o no propiedades pagadas
- Período de análisis

**Información incluida:**

- Propiedad y propietario
- Saldo adeudado/a favor
- Expensas pendientes
- Histórico de pagos

**Uso:** Gestión de cobranza, notificaciones a morosos

#### Ingresos por Período

**Descripción:** Dinero recaudado en un período específico

**Parámetros:**

- Rango de fechas
- Desglose por mes/semana

**Información incluida:**

- Ingresos diarios/semanales/mensuales
- Gráfico de tendencia de ingresos
- Promedio de recaudación
- Comparativa con períodos anteriores

**Uso:** Análisis de flujo de caja, forecasting

### Reportes de Propiedades

#### Inventario de Propiedades

**Descripción:** Listado completo de todas las propiedades

**Parámetros:**

- Filtrar por tipo de propiedad
- Filtrar por bloque o ubicación
- Incluir/excluir desocupadas

**Información incluida:**

- Código y descripción de propiedad
- Ubicación (bloque, piso, número)
- Tipo de propiedad
- Área en m²
- Propietario actual
- Estado (Ocupada/Desocupada)
- Cuota base

**Uso:** Auditoría de activos, conocer inventario actualizado

#### Ocupación de Propiedades

**Descripción:** Estado de ocupación del condominio

**Parámetros:**

- Desglose por bloque
- Incluir propiedades en venta/alquiler

**Información incluida:**

- Total de propiedades
- Propiedades ocupadas
- Propiedades desocupadas
- Porcentaje de ocupación
- Gráfico de distribución
- Propiedades en venta/alquiler

**Uso:** Análisis de mercado interno, planificación

#### Asignaciones de Propiedades

**Descripción:** Relación entre propiedades y usuarios

**Parámetros:**

- Filtrar por usuario/propietario
- Período de análisis
- Incluir asignaciones pasadas

**Información incluida:**

- Propiedad
- Usuario(s) asignado(s)
- Rol de cada usuario (Propietario, Inquilino)
- Fechas de asignación
- Estado

**Uso:** Auditoría de asignaciones, gestión de permisos

### Reportes de Expensas

#### Detalle de Expensas

**Descripción:** Desglose detallado de todas las expensas

**Parámetros:**

- Período (mes, trimestre, año)
- Filtrar por categoría
- Filtrar por tipo (Ordinaria/Extraordinaria)

**Información incluida:**

- Fecha de expensa
- Categoría
- Descripción
- Monto total
- Propiedades afectadas
- Estado (Pagada/Pendiente)
- Responsable

**Uso:** Análisis de gastos, presupuesto

#### Análisis de Mora

**Descripción:** Expensas vencidas sin pagar

**Parámetros:**

- Fecha de corte
- Filtrar por categoría
- Ordenar por monto o días de atraso

**Información incluida:**

- Propiedad y propietario
- Expensa adeudada
- Monto adeudado
- Fecha de vencimiento
- Días de atraso
- Intereses por mora
- Total con mora

**Uso:** Gestión de cobranza, notificaciones

#### Comparativa de Expensas

**Descripción:** Comparación de gastos entre períodos

**Parámetros:**

- Período 1 y Período 2 a comparar
- Por categoría o total

**Información incluida:**

- Categoría de expensa
- Monto período 1
- Monto período 2
- Diferencia
- Porcentaje de cambio
- Gráficos comparativos

**Uso:** Análisis de tendencias, detectar anomalías

#### Distribución de Expensas por Propiedad

**Descripción:** Cuánto paga cada propiedad en expensas

**Parámetros:**

- Período
- Incluir pagos y pendientes

**Información incluida:**

- Propiedad
- Total de expensas asignadas
- Total pagado
- Total pendiente
- Porcentaje de pago
- Desglose por categoría

**Uso:** Análisis individual, cobro selectivo

### Reportes de Recursos Compartidos

#### Ocupación de Recursos

**Descripción:** Uso de recursos compartidos

**Parámetros:**

- Período de análisis
- Filtrar por recurso específico

**Información incluida:**

- Nombre del recurso
- Días disponibles
- Reservas confirmadas
- Reservas pendientes
- Tasa de ocupación (%)
- Horarios más usados
- Usuario con más reservas

**Uso:** Análisis de demanda, mejora de servicios

#### Reservas Realizadas

**Descripción:** Detalle de todas las reservas

**Parámetros:**

- Período
- Filtrar por recurso o usuario
- Incluir canceladas

**Información incluida:**

- Usuario que reservó
- Recurso reservado
- Fecha y hora
- Duración
- Estado (Aprobada, Pendiente, Cancelada)
- Costo (si aplica)

**Uso:** Auditoría de reservas, estadísticas de uso

### Reportes de Usuarios

#### Directorio de Usuarios

**Descripción:** Listado de todos los usuarios del sistema

**Parámetros:**

- Filtrar por rol (Administrador, Propietario, Inquilino)
- Filtrar por estado (Activo/Inactivo)

**Información incluida:**

- Nombre completo
- Email
- Teléfono
- Rol
- Propiedades asignadas
- Estado de cuenta (si aplica)
- Última actividad

**Uso:** Gestión de usuarios, contacto masivo

#### Permisos de Usuarios

**Descripción:** Qué permisos tiene cada usuario

**Parámetros:**

- Filtrar por rol
- Filtrar por módulo

**Información incluida:**

- Usuario
- Rol
- Permisos otorgados
- Módulos a los que tiene acceso
- Fecha de asignación

**Uso:** Auditoría de seguridad, revisión de permisos

---

## Características Avanzadas de Reportes

### Programar reportes recurrentes

1. Al generar un reporte, busca "Programar"
2. Selecciona frecuencia:
   - Diario
   - Semanal (elige día)
   - Mensual (elige día)
3. Ingresa email para recibir reporte
4. Guarda programación
5. Recibirás reporte automáticamente en el email

### Guardar configuración de reporte

1. Después de configurar un reporte
2. Haz clic en "Guardar como Plantilla"
3. Dale un nombre descriptivo
4. Próximas veces puedes cargarlo rápidamente

### Exportar datos

#### A Excel

1. Generar reporte
2. Haz clic en "Exportar" > "Excel"
3. Se descargará archivo .xlsx
4. Puedes editarlo en Excel, hacer cálculos adicionales

#### A PDF

1. Generar reporte
2. Haz clic en "Exportar" > "PDF"
3. Se descargará documento PDF imprimible
4. Incluye gráficos e información formateada

#### A CSV

1. Generar reporte
2. Haz clic en "Exportar" > "CSV"
3. Se descargará archivo de datos
4. Compatible con cualquier aplicación de datos

### Compartir reportes

1. Generar reporte
2. Haz clic en "Compartir"
3. Selecciona usuarios a quienes enviar
4. Puedes adjuntar mensaje
5. Envía por email

### Crear dashboards personalizados

Algunos reportes pueden combinarse en dashboards:

1. Selecciona "Crear Dashboard"
2. Elige reportes a incluir
3. Personaliza layout
4. Guarda dashboard
5. Accede rápidamente a múltiples reportes

---

## Consejos para Usar Reportes

### Mejores prácticas

- **Revisa regularmente:** Ejecuta reportes mensualmente para mantenerse actualizado
- **Establece alertas:** Programa reportes de mora para identificar deudores
- **Compara períodos:** Usa reportes comparativos para detectar tendencias
- **Documenta:** Descarga y guarda reportes importantes para auditoría
- **Comparte información:** Envía resúmenes a residentes cuando sea apropiado

### Resolución de problemas

| Problema                 | Posible Causa                  | Solución                   |
| ------------------------ | ------------------------------ | -------------------------- |
| Reporte no muestra datos | Sin datos para el período      | Cambia fechas o filtros    |
| Reporte tarda mucho      | Mucha información seleccionada | Filtra más, reduce período |
| Números no coinciden     | Parámetros incorrectos         | Revisa filtros y fechas    |
| No puedo descargar       | Permisos insuficientes         | Contacta administrador     |

### Interpretación de gráficos

- **Gráficos de línea:** Muestran tendencias a lo largo del tiempo
- **Gráficos de barra:** Comparan categorías o períodos
- **Gráficos de pastel:** Muestran composición o porcentajes
- **Tablas:** Detallan información específica

---

## Acceso por Rol

### Administrador

- Acceso a todos los reportes
- Puede programar reportes
- Puede compartir con otros usuarios

### Personal de Condominio

- Reportes financieros y de propiedades
- Reportes de expensas y mora
- Reportes de recursos

### Propietario/Inquilino

- Solo su estado de cuenta
- Reporte de sus reservas
- Historial de pagos

---

[← Volver al Manual de Usuario](Manual_De_Usuario.md)
