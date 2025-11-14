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

# 5. Requerimientos No Funcionales

## 5.1 Rendimiento  
| ID  | Requisito | Medida |
|-----|-----------|--------|
| RNF-01 | El sistema debe responder a consultas de disponibilidad en menos de 3 segundos. | ≤ 3 s |
| RNF-02 | El sistema debe procesar una reserva completa (registro, verificación, confirmación) en menos de 5 segundos. | ≤ 5 s |
| RNF-03 | Debe soportar al menos 300 usuarios concurrentes sin degradación notable del rendimiento. | ≥ 300 usuarios |

## 5.2 Usabilidad  
| ID  | Requisito | Medida |
|-----|-----------|--------|
| RNF-04 | La interfaz de usuario debe permitir aprender las funciones básicas en menos de 30 minutos. | ≤ 30 min |
| RNF-05 | Los usuarios cometerán menos del 1 % de errores en la operación de reservas tras entrenamiento inicial. | < 1 % errores |
| RNF-06 | El sistema debe ser accesible desde dispositivos móviles, tabletas y PC sin pérdida de funcionalidad. | Responsive design |

## 5.3 Disponibilidad y Mantenibilidad  
| ID  | Requisito | Medida |
|-----|-----------|--------|
| RNF-07 | El sistema debe estar disponible al menos 99,9% del horario académico definido (7 a.m. – 6 p.m.). | ≥ 99.9 % |
| RNF-08 | El tiempo máximo de restauración tras una falla no debe superar los 30 minutos fuera del horario laboral. | ≤ 30 min |
| RNF-09 | El sistema debe permitir realizar mantenimiento sin interrumpir más del 2 % del tiempo de operación semanal. | ≤ 2 % downtime |

## 5.4 Seguridad  
| ID  | Requisito | Medida |
|-----|-----------|--------|
| RNF-10 | Todas las conexiones entre cliente y servidor deben hacerse mediante HTTPS con TLS 1.2 o superior. | TLS 1.2+ |
| RNF-11 | Las contraseñas de los usuarios deben almacenarse con cifrado robusto (bcrypt o SHA-512). | Hash seguro |
| RNF-12 | No debe existir acceso cruzado de datos entre usuarios de distinto rol (estudiante/administrador/profesor). | 0% acceso no autorizado |

## 5.5 Compatibilidad  
| ID  | Requisito | Medida |
|-----|-----------|--------|
| RNF-13 | El sistema debe funcionar en los navegadores modernos: Chrome, Firefox, Edge y Safari (versión soportada de los últimos 2 años). | Navegadores modernos |
| RNF-14 | El sistema debe poder ejecutarse en los entornos institucionales existentes (Linux/Windows con Python 3.10+). | Compatibilidad entorno |
| RNF-15 | La base de datos SQLite debe poder migrarse a un motor más robusto (MySQL/PostgreSQL) sin modificación funcional mayor. | Migración compatible |

## 5.6 Escalabilidad  
| ID  | Requisito | Medida |
|-----|-----------|--------|
| RNF-16 | El sistema debe permitir ampliar de 300 a 1000 usuarios concurrentes sin necesidad de rediseño sustancial. | ≥ 1000 usuarios |
| RNF-17 | La arquitectura debe permitir añadir nuevos laboratorios y equipos sin alterar la lógica básica del sistema. | Extensible |

## 5.7 Localización e Internacionalización  
| ID  | Requisito | Medida |
|-----|-----------|--------|
| RNF-18 | La interfaz debe estar preparada para cambio de idioma (español/inglés) sin recompilar. | i18n |
| RNF-19 | Los formatos de fecha y hora se adaptarán a la región (Colombia por defecto) con opción de cambio. | Formato regional |

## 5.8 Auditoría y Registro  
| ID  | Requisito | Medida |
|-----|-----------|--------|
| RNF-20 | Todas las acciones críticas (registro/modificación/cancelación de reserva) deben registrarse con usuario, timestamp y acción en tabla de logs. | 100% registro |
| RNF-21 | Los logs deben conservarse al menos 12 meses y deben permitir filtrado por usuario, acción y fecha. | ≥ 12 meses |

