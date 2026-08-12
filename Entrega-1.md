# Ristoquia — Software Requirements Specification (SRS)
### Deliverable 1: Project Definition and Software Requirements Specification
### Basado en ISO/IEC/IEEE 29148:2011

> Este documento está listo para copiarse a la GitHub Wiki del proyecto (`Eder-Ceballos/P1`).
> Los campos marcados con `[EQUIPO: ...]` requieren una decisión o dato que el equipo debe confirmar (integrantes, tecnologías finales, video, etc.).

---

## 1. Introduction

### 1.1. Product perspective

Ristoquia es un producto de software independiente (*standalone*) para la gestión financiera personal. No es un componente de un sistema empresarial mayor; es el sistema completo.

El producto se construye con **Django**, expuesto como un **servicio web (API REST)**. Esta decisión arquitectónica es intencional: el backend desacopla la lógica de negocio de la capa de presentación para que, en una primera fase, sea consumido por un cliente **web**, y en fases posteriores por una **aplicación móvil** sin necesidad de reescribir la lógica del servidor.

- **a) System interfaces:** Ristoquia no depende de ningún sistema empresarial externo para operar. Es el sistema principal.
- **b) User interfaces:** Interfaz web (navegador) responsive en la primera versión; cliente móvil nativo/híbrido en versiones futuras, ambos consumiendo la misma API REST.
- **c) Hardware interfaces:** No requiere hardware especializado. El cliente requiere un dispositivo (computador o smartphone) con navegador web o sistema operativo móvil compatible.
- **d) Software interfaces:** Backend en Django (Django REST Framework para exponer la API); base de datos relacional **MySQL** como motor de persistencia vía el ORM de Django; servicios externos de lectura de correo (API IMAP / Gmail API) para la captura automática de transacciones (HU-01).
- **e) Communications interfaces:** Comunicación cliente-servidor vía HTTPS/REST (JSON); acceso a bandeja de correo del usuario mediante protocolo IMAP o API del proveedor de correo para la lectura de notificaciones bancarias.
- **f) Memory:** Sin restricciones especiales; se rige por los límites estándar del servidor/infraestructura donde se despliegue.
- **g) Operations:** El servicio debe operar de forma continua (24/7), ya que la captura automática de transacciones (HU-01) depende de la lectura oportuna de mensajes entrantes.
- **h) Site adaptation requirements:** Ninguno; se despliega como SaaS en la nube, sin instalación específica por sitio del cliente.

### 1.2. Product functions

Ristoquia permite a una persona centralizar y automatizar el control de sus finanzas personales:

- Captura automática de transacciones desde SMS/correos bancarios.
- Registro manual de gastos.
- Categorización automática y manual de movimientos.
- Gestión de múltiples cuentas (débito, crédito, efectivo) y sus saldos.
- Definición de presupuestos por categoría con alertas al superar el límite.
- Registro de suscripciones recurrentes con recordatorio previo al cobro.
- Visualización gráfica de ingresos vs. gastos (dashboard).
- Definición y seguimiento de metas de ahorro.
- Generación de feedback financiero mensual automatizado.
- Autenticación de usuario y pantalla principal (home) de consulta de gastos.

### 1.3. User characteristics

- Personas naturales interesadas en organizar sus finanzas personales, sin necesidad de conocimientos contables o financieros previos.
- Usuarios con alfabetización digital básica: manejo habitual de aplicaciones web/móviles y correo electrónico.
- Hispanohablantes (interfaz y notificaciones en español).
- No se asume experiencia técnica; el usuario no debe interpretar datos crudos (SMS/correos), el sistema lo hace por él.

### 1.4. Limitations

- **a) Regulatory policies:** El sistema maneja datos financieros personales, por lo que debe cumplir con la Ley 1581 de 2012 (Habeas Data, Colombia) sobre protección de datos personales.
- **b) Hardware limitations:** Ninguna específica más allá de un dispositivo con navegador o sistema operativo móvil estándar.
- **c) Interfaces to other applications:** La captura automática depende de permisos y disponibilidad de la API del proveedor de correo/SMS del usuario; estas integraciones están sujetas a las políticas de terceros.
- **d) Parallel operation:** No aplica; no reemplaza un sistema legado.
- **e) Audit functions:** El sistema debe registrar (log) cada transacción generada automáticamente, indicando el origen (SMS/correo) para trazabilidad.
- **f) Control functions:** Validación de fondos antes de aplicar un gasto (HU-04); recálculo de porcentaje de presupuesto consumido (HU-03).
- **g) Signal handshake protocols:** No aplica.
- **h) Quality requirements:** La captura automática por expresiones regulares debe minimizar falsos positivos/negativos al interpretar mensajes bancarios.
- **i) Criticality of the application:** Media — no es un sistema de misión crítica, pero maneja datos financieros y personales sensibles.
- **j) Safety and security considerations:** El sistema no debe almacenar contraseñas ni PIN bancarios; los datos en tránsito y en reposo deben protegerse (HTTPS, cifrado de credenciales de acceso al correo).
- **k) Physical/mental considerations:** No aplica.

---

## 2. References

- Historias de usuario del backlog del proyecto: https://github.com/Eder-Ceballos/P1/issues (HU-01 a HU-10)
- ISO/IEC/IEEE 29148:2011 — Requirements specification template.
- Mazo & Jaramillo, *Towards a new template for the specification of requirements in semi-structured natural language*.
- **Problema a resolver:** las personas no tienen visibilidad centralizada de sus movimientos financieros porque estos están dispersos entre distintas cuentas y canales (SMS, correos bancarios, efectivo), lo que dificulta controlar gastos, cumplir presupuestos y alcanzar metas de ahorro.

---

## 3. Specific requirements

Identificación: **FR** (funcionales), **UR** (usabilidad), **DBR** (base de datos lógica), **CR** (restricciones).

### 3.1. Functions

**Origen: HU-01 — Captura automática de transacciones**
- **FR01.** El sistema deberá (*shall*) utilizar expresiones regulares para procesar el contenido de los SMS entrantes con el fin de extraer datos de transacciones bancarias.
- **FR02.** El sistema deberá utilizar expresiones regulares para procesar el contenido de los correos bancarios entrantes con el fin de extraer datos de transacciones.
- **FR03.** El sistema deberá generar y guardar automáticamente un registro de transacción cuando se valide una coincidencia en un SMS o correo.
- **FR04.** El sistema deberá actualizar el saldo de la cuenta vinculada inmediatamente después de registrar una transacción capturada automáticamente.

**Origen: HU-02 — Categorización de movimientos**
- **FR05.** El sistema deberá permitir asignar automáticamente una categoría a una transacción con base en reglas predefinidas.
- **FR06.** El sistema deberá permitir al usuario asignar o reasignar manualmente la categoría de una transacción.
- **FR07.** El sistema deberá permitir al usuario consultar el gasto total acumulado filtrado por categoría.
- **FR08.** El sistema deberá permitir al usuario consultar el gasto total acumulado filtrado por un rango de fechas de inicio y fin.

**Origen: HU-03 — Configuración y alertas de presupuesto**
- **FR09.** El sistema deberá permitir al usuario crear un presupuesto definiendo un monto límite para una categoría específica.
- **FR10.** El sistema deberá recalcular el porcentaje consumido de un presupuesto cada vez que se registre una nueva transacción en la categoría asociada.
- **FR11.** El sistema deberá enviar una notificación al usuario en el momento en que el consumo de un presupuesto alcance o supere el 100% del límite establecido.

**Origen: HU-04 — Gestión de cuentas bancarias y saldos**
- **FR12.** El sistema deberá permitir al usuario registrar múltiples cuentas indicando nombre, tipo y saldo actual.
- **FR13.** El sistema deberá validar la disponibilidad de fondos en una cuenta antes de aplicar una transacción de gasto.

**Origen: HU-05 — Recordatorio anticipado de suscripciones**
- **FR14.** El sistema deberá permitir al usuario registrar una suscripción indicando nombre del servicio, monto y día de cobro mensual.
- **FR15.** El sistema deberá calcular automáticamente los días restantes hasta el próximo cobro de una suscripción.
- **FR16.** El sistema deberá enviar una notificación N días antes de la fecha de cobro programada de una suscripción.

**Origen: HU-06 — Visualización gráfica de estadísticas**
- **FR17.** El sistema deberá mostrar un dashboard con gráficos que agrupen los gastos por categoría.
- **FR18.** El sistema deberá actualizar los gráficos del dashboard dinámicamente según el periodo de tiempo seleccionado por el usuario.
- **FR19.** El sistema deberá mostrar indicadores comparativos de ingresos frente a gastos para el periodo seleccionado.

**Origen: HU-07 — Seguimiento de metas financieras**
- **FR20.** El sistema deberá permitir al usuario definir una meta de ahorro con un monto objetivo.
- **FR21.** El sistema deberá calcular y mostrar gráficamente el porcentaje de avance hacia la meta de ahorro con base en el ahorro actual.

**Origen: HU-08 — Feedback financiero mensual**
- **FR22.** El sistema deberá consolidar todas las transacciones y presupuestos del periodo al cierre de cada mes.
- **FR23.** El sistema deberá generar un informe automático mensual indicando si se cumplieron los presupuestos y sugiriendo recomendaciones con base en el consumo.

**Origen: HU-09 — Registro de gastos manualmente**
- **FR24.** El sistema deberá permitir al usuario crear manualmente un registro de gasto.
- **FR25.** El sistema deberá permitir al usuario asignar la cuenta asociada a un gasto creado manualmente.

**Origen: HU-10 — Interfaz gráfica mínima**
- **FR26.** El sistema deberá permitir a un usuario registrado autenticarse mediante credenciales (inicio de sesión).
- **FR27.** El sistema deberá mostrar una pantalla principal (home) con los gastos del usuario.
- **FR28.** El sistema deberá permitir al usuario crear una transacción desde la pantalla principal.

*(Total: 28 requisitos funcionales — supera el mínimo de 20 solicitado.)*

### 3.2. Usability requirements

- **UR01.** Un usuario nuevo deberá poder completar el registro manual de un gasto en un máximo de 3 pasos.
- **UR02.** El usuario deberá poder consultar el saldo actual de todas sus cuentas en una sola pantalla, sin navegación adicional.
- **UR03.** Al menos el 90% de los usuarios evaluados en pruebas de usabilidad deberán poder crear un presupuesto sin asistencia externa.
- **UR04.** El sistema deberá presentar los mensajes de error en español, con lenguaje comprensible sin conocimientos técnicos.
- **UR05.** El dashboard deberá renderizar los gráficos de categorías en un máximo de 2 segundos bajo condiciones normales de red.
- **UR06.** Un usuario nuevo deberá poder completar el proceso de registro de cuenta en un promedio máximo de 2 minutos.

*(Total: 6 — supera el mínimo de 5 solicitado.)*

### 3.3. Logical database requirements

- **DBR01.** El sistema deberá almacenar cada transacción con, al menos: monto, fecha, categoría, cuenta asociada y origen (manual o automático).
- **DBR02.** El sistema deberá mantener una relación uno-a-muchos entre Usuario y Cuentas.
- **DBR03.** El sistema deberá mantener una relación uno-a-muchos entre Cuenta y Transacciones.
- **DBR04.** El sistema deberá garantizar integridad referencial de forma que ninguna Transacción pueda existir sin una Cuenta y una Categoría asociadas.
- **DBR05.** El sistema deberá conservar el historial de transacciones por al menos 12 meses para permitir la generación de reportes mensuales e históricos.
- **DBR06.** El sistema deberá almacenar cada suscripción con nombre del servicio, monto, día de cobro y cuenta asociada.

*(Total: 6 — supera el mínimo de 5 solicitado.)*

### 3.4. Constraints

- **CR01.** El sistema deberá implementarse utilizando Django como backend, exponiendo sus funcionalidades mediante una API REST consumible por un cliente web y, en fases posteriores, por una aplicación móvil.
- **CR02.** El sistema deberá cumplir con la Ley 1581 de 2012 (Habeas Data, Colombia) para el tratamiento de datos financieros personales.
- **CR03.** El sistema no deberá almacenar contraseñas ni PIN bancarios del usuario.
- **CR04.** La lógica de negocio deberá mantenerse desacoplada de la capa de presentación (arquitectura API-first) para soportar múltiples clientes (web y móvil) sin duplicar reglas de negocio.
- **CR05.** El sistema deberá utilizar MySQL como motor de base de datos relacional.
- **CR06.** `[EQUIPO: confirmar proveedor de despliegue/hosting]`

