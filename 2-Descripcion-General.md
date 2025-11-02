**2.1 Perspectiva del Producto**

A continuación, se presenta el diagrama de contexto del SGTL (Sistema de Gestión de Turnos en Laboratorios), el cual muestra la relación entre el sistema y los principales actores externos que interactúan con él.

En este diagrama se puede observar cómo los Administradores, Profesores y Estudiantes realizan sus acciones dentro del sistema, tales como reservar equipos o espacios, modificar horarios, consultar disponibilidad, o gestionar el mantenimiento de los recursos. También se incluyen las conexiones con elementos externos como la base de datos institucional, que almacena la información de los usuarios y las reservas, y el servidor de correo electrónico, encargado de enviar las notificaciones automáticas de confirmación o recordatorio.

Este diagrama permite comprender de manera general las interacciones entre los usuarios y el sistema, así como el flujo básico de información que ocurre entre los diferentes actores, tal como se muestra en la siguiente figura.

<img width="781" height="531" alt="diagramaproducto drawio" src="https://github.com/user-attachments/assets/bc1da77c-2c6d-40f9-b313-0a83ad18ad45" />


---

**2.2 Funciones del Producto**

El SGTL deberá proporcionar las siguientes funciones principales:

* **Gestión de usuarios:** permitir el inicio de sesión y autenticación mediante el número de carnet institucional.

* **Reservas:** permitir crear, consultar, reprogramar o cancelar turnos de uso de equipos o zonas del laboratorio.

* **Validación de disponibilidad:** verificar en tiempo real los equipos disponibles y prevenir conflictos de horario.

* **Control de aforo:** restringir el número de reservas simultáneas en función de la capacidad de cada laboratorio.

* **Gestión de mantenimiento:** permitir al administrador bloquear temporalmente equipos por reparaciones o calibración.

* **Notificaciones automáticas:** enviar correos o alertas internas antes de cada turno reservado.

* **Historial de uso:** registrar cada reserva, uso y modificación para fines de auditoría o reportes.

* **Configuración administrativa:** definir horarios permitidos, límites de uso y políticas de reserva.

---

**2.3 Clases y Características de Usuario**

El SGTL será utilizado por distintos tipos de usuarios, cada uno con permisos diferentes:

| **Tipo de Usuario** | **Descripción** | **Acciones principales** |
|----------------------|------------------|--------------------------|
| **Estudiantes** | Usuarios que reservan equipos o zonas para prácticas o trabajos académicos. | Crear, cancelar o reprogramar reservas propias. |
| **Profesores** | Docentes que pueden reservar laboratorios o equipos para sus clases. | Crear reservas grupales o individuales. |
| **Administrador** | Responsable de la gestión general del sistema. | Controlar horarios, límites de uso, aforo y generar reportes. |

---

**2.4 Entorno Operativo**

Sistema operativo: Windows 11 o Linux Ubuntu 20.04 o superior.
Procesador: Intel Core i3 (2.0 GHz), equivalente o superior.
Memoria RAM: 4 GB mínimo.
Almacenamiento: 1 GB libre.
Pantalla: Resolución mínima de 1366x768 píxeles.

---

**2.5 Restricciones de Diseño e Implementación**

* Solo se podrá acceder al sistema con el carnet institucional.

* El máximo de usuarios activos diarios será de 300.

* Cada reserva tendrá una duración máxima de 2 horas.

* Las reservas estarán disponibles solo en la jornada diurna.

* El sistema debe ser accesible desde computadores y dispositivos móviles.

* Los datos deberán guardarse de forma segura y confidencial.

* Todas las notificaciones se enviarán usando el correo institucional.

Estas restricciones garantizan que el sistema funcione correctamente dentro del entorno académico.

---

**2.6 Guía de uso del sistema**

El proyecto incluirá los siguientes documentos para ayudar a los usuarios:

* Manual del usuario: explica cómo ingresar, reservar y modificar turnos.

* Manual del administrador: detalla las funciones de control, mantenimiento y configuración.

* Guía rápida en línea: disponible dentro del sistema, con pasos básicos de uso.

* Todos los documentos estarán disponibles en formato PDF y en línea.

---

**2.7 Suposiciones y Dependencias**

* Se asume que los usuarios tienen conexión estable a internet.

* El sistema usará los datos de los usuarios registrados en la institución.

* El servidor de la universidad estará activo y con suficiente capacidad.

* El correo institucional funcionará correctamente para enviar notificaciones.

* Si cambia alguna política de la institución (por ejemplo, sobre el acceso o la seguridad), se deberán hacer ajustes en el sistema.

Estas suposiciones son importantes para garantizar el correcto funcionamiento del sistema.