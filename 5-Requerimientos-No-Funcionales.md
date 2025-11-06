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



| **Descripción de la restricción** | **Usuario que expresa esta restricción** | **Justificación para esta restricción** |
|-----------------------------------|------------------------------------------|------------------------------------------|
| Solo los usuarios con correo institucional podrán registrarse e iniciar sesión. | Departamento de tecnología e infraestructura | Garantiza la seguridad del acceso y evita el uso no autorizado del sistema por personas ajenas a la institución. |



| **Descripción de la restricción** | **Usuario que expresa esta restricción** | **Justificación para esta restricción** |
|-----------------------------------|------------------------------------------|------------------------------------------|
| Cada reserva tendrá una duración máxima de dos horas y no podrá solaparse con otras. | Administrador del laboratorio | Permite un uso equitativo de los equipos y evita conflictos entre usuarios por disponibilidad. |

## 5.3 Restricciones de Tecnología

## Restricción 1
| **Campo** | **Valor** |
|------------|------------|
| **Descripción de la restricción** | El sistema debe desarrollarse utilizando el lenguaje **Python** y el framework **Django**. |
| **Usuario que expresa esta restricción** | Departamento de Tecnología Institucional. |
| **Justificación para esta restricción** | El equipo de desarrollo tiene experiencia en Django y facilita la integración con sistemas internos. |
| **¿Pueden ser decisiones de diseño tomadas antes de iniciar el diseño?** | Sí. |

---

## Restricción 2
| **Campo** | **Valor** |
|------------|------------|
| **Descripción de la restricción** | La base de datos principal debe ser **SQLite** por su facilidad de configuración y compatibilidad con Django. |
| **Usuario que expresa esta restricción** | Coordinación de infraestructura tecnológica. |
| **Justificación para esta restricción** | Permite un despliegue rápido y sin dependencias externas en servidores institucionales. |
| **¿Pueden ser decisiones de diseño tomadas antes de iniciar el diseño?** | Sí. |

---

## Restricción 3
| **Campo** | **Valor** |
|------------|------------|
| **Descripción de la restricción** | El sistema debe ser accesible desde navegadores modernos y dispositivos móviles (responsive design). |
| **Usuario que expresa esta restricción** | Dirección Académica y Administrativa. |
| **Justificación para esta restricción** | Garantiza el acceso al sistema por parte de todos los usuarios (estudiantes, profesores y administradores). |
| **¿Pueden ser decisiones de diseño tomadas antes de iniciar el diseño?** | Sí. |

---

## Restricción 4
| **Campo** | **Valor** |
|------------|------------|
| **Descripción de la restricción** | El servidor debe operar sobre un entorno Linux o Windows con soporte para Python 3.10+. |
| **Usuario que expresa esta restricción** | Área de Sistemas e Infraestructura. |
| **Justificación para esta restricción** | Asegura compatibilidad con los servicios institucionales actuales. |
| **¿Pueden ser decisiones de diseño tomadas antes de iniciar el diseño?** | Sí. |

# 5.4 Requisitos Significativos de Arquitectura

## Listado de Requisitos con Atributos de Calidad

| **ID Requisito** | **Descripción** | **Atributo de Calidad Relacionado** | **Medida** |
|------------------|-----------------|------------------------------------|-------------|
| ASR001 | Consultar disponibilidad de laboratorios en menos de 3 segundos | Rendimiento | ≤ 3 segundos |
| ASR002 | Registrar una reserva y recibir confirmación en menos de 5 segundos | Rendimiento | ≤ 5 segundos |
| ASR003 | Escalar de 50 a 300 usuarios concurrentes sin pérdida de rendimiento | Capacidad | 300 usuarios activos simultáneos |
| ASR004 | Alta disponibilidad de acceso entre 7:00 a.m. y 6:00 p.m. | Disponibilidad | 99.9% en horario académico |
| ASR005 | Aislamiento de datos entre estudiantes y profesores | Seguridad | 0% acceso cruzado |
| ASR006 | Comunicación cifrada entre cliente y servidor | Seguridad | HTTPS / TLS 1.2 o superior |
| ASR007 | Autenticación robusta con contraseñas cifradas | Seguridad | SHA-512 o superior |
| ASR008 | Registro automático de logs ante acciones críticas | Mantenibilidad | 100% de eventos críticos registrados |

---

## 5.4.1 Escenarios de Calidad

### Escenario 1: Consulta de Disponibilidad de Laboratorio

| **Elemento** | **Descripción** |
|---------------|----------------|
| **ID** | EC001 |
| **Fuente** | Usuario (estudiante o profesor) |
| **Estímulo** | Solicita disponibilidad de un laboratorio o equipo |
| **Artefacto** | Módulo de reservas |
| **Ambiente** | En operación normal |
| **Respuesta** | Mostrar disponibilidad actualizada sin errores |
| **Medida de Respuesta** | Menos de 3 segundos |

---

### Escenario 2: Registro de Reserva

| **Elemento** | **Descripción** |
|---------------|----------------|
| **ID** | EC002 |
| **Fuente** | Usuario autenticado |
| **Estímulo** | Realiza una reserva de laboratorio o equipo |
| **Artefacto** | Módulo de gestión de reservas |
| **Ambiente** | Operación normal con varios usuarios activos |
| **Respuesta** | Confirmar y almacenar la reserva exitosamente |
| **Medida de Respuesta** | ≤ 5 segundos por transacción |

---

### Escenario 3: Seguridad y Aislamiento de Datos

| **Elemento** | **Descripción** |
|---------------|----------------|
| **ID** | EC003 |
| **Fuente** | Usuario intentando acceder a reservas ajenas |
| **Estímulo** | Solicitud de información de otro usuario |
| **Artefacto** | Módulo de autenticación y roles |
| **Ambiente** | Sistema en uso por múltiples usuarios simultáneos |
| **Respuesta** | Denegar acceso y registrar intento no autorizado |
| **Medida de Respuesta** | 0% acceso cruzado, registro inmediato del intento |

---

### Escenario 4: Disponibilidad del Sistema

| **Elemento** | **Descripción** |
|---------------|----------------|
| **ID** | EC004 |
| **Fuente** | Usuarios del sistema (todos los roles) |
| **Estímulo** | Acceso durante horario de clases |
| **Artefacto** | Infraestructura completa (backend, base de datos, red) |
| **Ambiente** | 7:00 a.m. – 6:00 p.m., lunes a viernes |
| **Respuesta** | Sistema operativo y accesible en todo momento |
| **Medida de Respuesta** | 99.9% disponibilidad en horario especificado |

---

### Escenario 5: Registro de Actividades Críticas

| **Elemento** | **Descripción** |
|---------------|----------------|
| **ID** | EC005 |
| **Fuente** | Administrador o sistema |
| **Estímulo** | Se modifica, cancela o aprueba una reserva |
| **Artefacto** | Módulo de auditoría y logs |
| **Ambiente** | En operación estándar |
| **Respuesta** | Registrar acción, usuario y hora exacta |
| **Medida de Respuesta** | 100% de los eventos críticos registrados en tiempo real |

**5.4 Requisitos Significativos de Arquitectura**

* a partir de esto como se va a programar
* son req q van a guiar la arquitectura del software
* Destacar (por tener evaluación numérica )
* listado de requisitos (Con atributos de calidad al que esta relacionado)
* Tabla

  **5.4.1 Escenario de Calidad**

    * Cuadro 
*     cada RF ---- Una historia o mas / dividir
*     Cada RNF001 --- escenario de calidad ( productiva, caótica, bajo de ataque de hacker, colapso, o la base de datos de detiene) evaluar escenario dependiendo el software (sistema)

atributo de calidad se va saber como se evalúa 

**Fuente:** quien es la persona del escenario (va estimular el sistema)

**Estimulo:** como se va ejecutar (opciones de registro de orden de pedido)

**Artefacto:** la pieza del software o todo la cual se enfrenta al escenario (Todo el sistema)

**Ambiente:** bajo con que situaciones se esta evaluando el sistema (en operación normal) (en ambiente productivo)

**Respuesta:** Que se espera que haga el sistema (lo que se espera del sistema)

**medida de respuesta:** (Numérica) no puede ser cualitativa (Menos de dos segundos) (80 horas / hombre)

* son req q van a guiar la arquitectura del software
* Destacar (por tener evaluación numérica )
* listado de requisitos (Con atributos de calidad al que esta relacionado)
* Tabla