**2.1 Perspectiva del Producto**

El Sistema de Gestión de Turnos en Laboratorios (SGTL) es una aplicación web que busca facilitar el proceso de reserva de equipos o espacios en los laboratorios de cómputo de la institución.
Este sistema ayudará a que los estudiantes, profesores y personal administrativo puedan organizar mejor el uso de los equipos, evitando confusiones o sobreocupación.

Actualmente, las reservas se hacen de forma manual o por medio de listas, lo que puede causar problemas como horarios cruzados, uso ineficiente de los equipos o falta de control sobre quién usa los laboratorios.
El SGTL solucionará esto al ofrecer un sistema automático, rápido y fácil de usar, accesible desde computadores y dispositivos móviles.

El sistema funcionará de manera independiente, pero en el futuro podría conectarse con otros servicios institucionales, como la base de datos de usuarios o el correo institucional para enviar notificaciones.

Los principales componentes del sistema serán:

* Módulo de autenticación: permitirá el acceso con el carnet institucional.

* Módulo de reservas: donde los usuarios podrán seleccionar la fecha, hora y equipo o zona que quieren usar.

* Módulo de administración: donde los encargados podrán controlar el aforo, bloquear equipos en mantenimiento y configurar los horarios.

* Módulo de notificaciones: enviará recordatorios y avisos sobre las reservas.

* Base de datos central: guardará la información de los usuarios, reservas y registros de uso.

En resumen, el SGTL será una herramienta digital que organiza los turnos de los laboratorios, mejora el control del uso de los recursos y ayuda a mantener un registro ordenado de todas las reservas.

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

Estas funciones garantizan que el sistema sea útil, práctico y adaptado a las necesidades reales de los laboratorios.

---

**2.3 Clases y Características de Usuario**

El SGTL será utilizado por distintos tipos de usuarios, cada uno con permisos diferentes:

| **Tipo de Usuario** | **Descripción** | **Acciones principales** |
|----------------------|------------------|--------------------------|
| **Estudiantes** | Usuarios que reservan equipos o zonas para prácticas o trabajos académicos. | Crear, cancelar o reprogramar reservas propias. |
| **Profesores** | Docentes que pueden reservar laboratorios o equipos para sus clases. | Crear reservas grupales o individuales. |
| **Personal de laboratorio** | Encargados de verificar el estado de los equipos y el cumplimiento de las normas. | Supervisar reservas y bloquear equipos si es necesario. |
| **Administrador** | Responsable de la gestión general del sistema. | Controlar horarios, límites de uso, aforo y generar reportes. |

---

**2.4 Entorno Operativo**

El sistema funcionará como una aplicación web alojada en los servidores de la institución.
Se podrá acceder desde cualquier dispositivo con conexión a internet, como computadores, tablets o celulares.

Entorno técnico básico:

* Servidor: Linux o Windows Server.

* Base de datos: MySQL o PostgreSQL.

* Lenguaje backend: Node.js, Python o Java.

* Frontend: HTML, CSS y JavaScript.

* Navegadores compatibles: Google Chrome, Mozilla Firefox, Microsoft Edge y Safari.

El sistema utilizará una conexión segura (HTTPS) para proteger los datos de los usuarios.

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

**2.6 Documentación del Usuario**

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

![Estado](https://img.shields.io/badge/estado-en%20progreso-yellow)
![Versión](https://img.shields.io/badge/versión-1.0-blue)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)
