## 5.1 Objetivos de Negocio

| **Descripción del objetivo** | **Tiempo de cumplimiento** | **Mejora esperada al negocio** |
|-------------------------------|-----------------------------|--------------------------------|
| Implementar un sistema web para gestionar reservas de laboratorios y equipos institucionales. | Antes del inicio del próximo semestre académico. | Reducción del 80% en conflictos de horarios y mejor control de recursos. |
| Optimizar la administración del uso de equipos y espacios mediante control de aforo y reportes automáticos. | Dentro de los primeros 6 meses posteriores a la implementación. | Mayor eficiencia operativa y trazabilidad en el uso de los laboratorios. |
| Reducir los procesos manuales de registro y asignación de turnos. | En el primer año de funcionamiento. | Disminución del 70% del tiempo invertido por el personal administrativo en la gestión de reservas. |
## 5.2 Restricciones de Negocio

| **Descripción de la restricción** | **Usuario que expresa esta restricción** | **Justificación para esta restricción** |
|-----------------------------------|------------------------------------------|------------------------------------------|
| El sistema debe estar completamente operativo antes del inicio del próximo semestre académico. | Coordinación de laboratorios | Es necesario garantizar la disponibilidad del sistema para gestionar los turnos de los estudiantes desde el primer día de clases. |
| Solo los usuarios con correo institucional podrán registrarse e iniciar sesión. | Departamento de tecnología e infraestructura | Garantiza la seguridad del acceso y evita el uso no autorizado del sistema por personas ajenas a la institución. |

## 5.3 Objetivos de Tecnología

## 5.3.1 Restricción
| Campo | Valor |
|-------|-------|
| **Descripción de la restricción** | El sistema debe desarrollarse con **Python 3.10+**, usando el framework **Django** y **SQLite** como motor de base de datos en la etapa de desarrollo. |
| **Usuario que expresa esta restricción** | Coordinación |
| **Justificación para esta restricción** | Son tecnologías enseñadas en el semestre, facilitan la implementación y despliegue local para pruebas y demostraciones. |
| **Nota** | En producción la BD podrá migrarse a PostgreSQL o MySQL si la institución lo requiere. |

---

## 5.3.2 Restricción
| Campo | Valor |
|-------|-------|
| **Descripción de la restricción** | La aplicación debe ser **accesible desde navegadores modernos** (Chrome, Firefox, Edge) y **responsive** para móviles y tablets. |
| **Usuario que expresa esta restricción** | Dirección Académica / Soporte TIC |
| **Justificación para esta restricción** | Los estudiantes y profesores usarán diferentes dispositivos; la compatibilidad garantiza accesibilidad y usabilidad. |

---

## 5.3.3 Restricción
| Campo | Valor |
|-------|-------|
| **Descripción de la restricción** | El envío de correos (confirmaciones, recordatorios, recuperación de contraseña) debe usar el **servidor SMTP institucional**. |
| **Usuario que expresa esta restricción** | Departamento de Infraestructura Tecnológica |
| **Justificación** | Políticas institucionales de seguridad y trazabilidad; evita depender de servicios externos no autorizados. |

---

## 5.3.4 Restricción
| Campo | Valor |
|-------|-------|
| **Descripción de la restricción** | El servidor de desarrollo/de pruebas deberá ejecutarse en un entorno local o institucional con soporte para Python (Linux o Windows). |
| **Usuario que expresa esta restricción** | Área de sistemas (infraestructura) |
| **Justificación para esta restricción** | Facilita el despliegue para demostraciones y evita problemas de permisos o políticas de red al usar servidores externos. |

---

## 5.3.5 Restricción
| Campo | Valor |
|-------|-------|
| **Descripción de la restricción** | Todas las comunicaciones entre cliente y servidor deben emplear **HTTPS (TLS 1.2+)** en entornos donde se permitan conexiones externas. |
| **Usuario que expresa esta restricción** | Coordinación del programa / Seguridad informática |
| **Justificación para esta restricción** | Protege credenciales y datos personales al evitar transmisiones en texto plano. |

---

# 5.5 RNF – Requerimientos No Funcionales (SGTL)

**RNF-001** – El sistema debe responder a las solicitudes del usuario (inicio de sesión, consulta de disponibilidad, creación de reserva, cancelación, etc.) en un máximo de **3 segundos**.

**RNF-002** – El sistema debe permitir que hasta **30 usuarios** operen simultáneamente sin degradación perceptible en el rendimiento.

**RNF-003** – El sistema debe detectar fallas o interrupciones y notificar automáticamente al **administrador del laboratorio**.

**RNF-004** – La interfaz debe ser intuitiva, clara y comprensible para todos los tipos de usuarios (estudiantes, profesores y administradores).

**RNF-005** – El sistema debe funcionar correctamente en **PC, tablets y teléfonos móviles** sin pérdida de funcionalidad.

**RNF-006** – La plataforma debe ser totalmente compatible con **Google Chrome, Mozilla Firefox, Microsoft Edge** y versiones actualizadas de navegadores móviles.

**RNF-007** – El diseño debe ajustarse automáticamente a diferentes resoluciones y tamaños de pantalla, garantizando una experiencia usable en dispositivos pequeños.

**RNF-008** – El sistema debe manejar múltiples reservas, cancelaciones y consultas de disponibilidad sin ralentizarse.

**RNF-009** – Los usuarios solo podrán acceder a funciones permitidas según su rol (estudiante, profesor o administrador del laboratorio).

**RNF-010** – Todas las acciones importantes del sistema (reservas, cancelaciones, reprogramaciones, accesos fallidos) deben registrarse con responsable, fecha y hora.

**RNF-011** – El sistema debe permitir la creación y edición de horarios, equipos y zonas del laboratorio sin retrasos perceptibles.

**RNF-012** – Debe limitarse el tamaño y tipo de archivos que los administradores puedan subir para documentación o reportes, evitando fallos o cargas indebidas.

**RNF-013** – El sistema debe permitir integración con servicios externos como **correo institucional (SMTP)** para envío de notificaciones y recordatorios.

**RNF-014** – La plataforma debe permitir a los administradores realizar configuraciones básicas (horarios, aforo, límites de reserva) sin necesidad de conocimientos técnicos avanzados.

# 5. Requerimientos No Funcionales  
Este capítulo describe los requisitos no funcionales del Sistema de Gestión de Turnos y Reservas de Laboratorio (SGTRL).  
Cada requisito incluye sus escenarios de calidad correspondientes.

---

# 5.5.1 Eficiencia de desempeño

## 5.1.1.1 RNF-001: Tiempo máximo de respuesta

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC001 |
| **Fuente** | Estudiante |
| **Estímulo** | Solicita disponibilidad de un equipo o laboratorio |
| **Artefacto** | Sistema SGTRL |
| **Ambiente** | Operación normal |
| **Respuesta** | Mostrar la disponibilidad del recurso solicitado |
| **Medida de Respuesta** | ≤ 3 segundos |

---

## 5.1.1.2 RNF-002: Uso concurrente

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC002 |
| **Fuente** | Múltiples usuarios |
| **Estímulo** | Consultas y reservas simultáneas |
| **Artefacto** | Backend del SGTRL |
| **Ambiente** | Uso en horario pico (por ejemplo, inscripción a laboratorios) |
| **Respuesta** | Atender solicitudes sin ralentización |
| **Medida de Respuesta** | Manejar 300 usuarios activos sin errores |

---

## 5.1.1.3 RNF-003: Procesamiento de operaciones críticas

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC003 |
| **Fuente** | Profesor |
| **Estímulo** | Confirma una reserva de laboratorio |
| **Artefacto** | Módulo de reservas |
| **Ambiente** | Operación normal |
| **Respuesta** | Registrar inmediatamente la reserva |
| **Medida** | ≤ 2 segundos |

---

# 5.5.2 Fiabilidad

## 5.5.2.1 RNF-004: Disponibilidad del sistema

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC004 |
| **Fuente** | Usuario general |
| **Estímulo** | Accede al sistema en horario de uso |
| **Artefacto** | Infraestructura SGTRL |
| **Ambiente** | Semestre académico |
| **Respuesta** | Sistema operativo sin interrupciones |
| **Medida** | 99% uptime |

---

## 5.5.2.2 RNF-005: Recuperación ante fallos

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC005 |
| **Fuente** | Administrador |
| **Estímulo** | Falla del servidor |
| **Artefacto** | Sistema SGTRL |
| **Ambiente** | Operación normal |
| **Respuesta** | Recuperación automática o manual asistida |
| **Medida** | ≤ 5 minutos |

---

# 5.3 Usabilidad

## 5.5.3.1 RNF-006: Facilidad de uso

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC006 |
| **Fuente** | Nuevo usuario |
| **Estímulo** | Primer uso del sistema |
| **Artefacto** | Interfaz gráfica web |
| **Ambiente** | Navegador web |
| **Respuesta** | Navegación clara y sin confusiones |
| **Medida** | Aprendizaje < 10 minutos |

---

## 5.2.1.4 RNF-007: Adaptabilidad visual

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC007 |
| **Fuente** | Usuario móvil |
| **Estímulo** | Acceso desde un dispositivo con pantalla pequeña |
| **Artefacto** | Frontend |
| **Ambiente** | Navegador móvil |
| **Respuesta** | Ajuste automático del contenido |
| **Medida** | Cumplimiento del diseño responsive |

---

# 5.5.4 Seguridad

## 5.5.4.1 RNF-008: Control de acceso por roles

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC008 |
| **Fuente** | Usuario no autorizado |
| **Estímulo** | Intenta acceder a funciones restringidas |
| **Artefacto** | Módulo de autenticación |
| **Ambiente** | Uso normal |
| **Respuesta** | Denegar acceso y registrar intento |
| **Medida** | 0% acceso no autorizado |

---

## 5.5.4.2 RNF-009: Cifrado de contraseñas

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC009 |
| **Fuente** | Administrador |
| **Estímulo** | Revisa seguridad del sistema |
| **Artefacto** | Base de datos de usuarios |
| **Ambiente** | Auditoría |
| **Respuesta** | Contraseñas cifradas |
| **Medida** | Hash irreversibles con SHA-256 |

---

# 5.5 Compatibilidad

## 5.5.5.1 RNF-010: Compatibilidad con navegadores

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC010 |
| **Fuente** | Usuario general |
| **Estímulo** | Accede desde distintos navegadores |
| **Artefacto** | Interfaz web |
| **Ambiente** | Navegadores soportados |
| **Respuesta** | Funcionamiento correcto |
| **Medida** | 100% compatibilidad |

---

## 5.5.5.2 RNF-011: Compatibilidad multiplataforma

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC011 |
| **Fuente** | Usuario |
| **Estímulo** | Usar el sistema en distintos dispositivos |
| **Artefacto** | Frontend y backend |
| **Ambiente** | Sistemas operativos soportados |
| **Respuesta** | Funcionalidad completa |
| **Medida** | Sin fallos en plataformas soportadas |

---

# 5.6 Mantenibilidad / Integración

## 5.5.6.1 RNF-012: Registro de logs

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC012 |
| **Fuente** | Administrador |
| **Estímulo** | Revisión de actividad |
| **Artefacto** | Módulo de auditoría |
| **Ambiente** | Operación normal |
| **Respuesta** | Registrar y mostrar logs |
| **Medida** | 100% de eventos críticos registrados |

---

## 5.5.6.1 RNF-013: Integración con sistemas externos

| Elemento | Descripción |
|----------|-------------|
| **ID** | EC013 |
| **Fuente** | Analista funcional |
| **Estímulo** | Conexión con servicio externo |
| **Artefacto** | Sistema completo |
| **Ambiente** | Software de terceros |
| **Respuesta** | Integración exitosa |
| **Medida** | Conectividad estable sin errores |

---
