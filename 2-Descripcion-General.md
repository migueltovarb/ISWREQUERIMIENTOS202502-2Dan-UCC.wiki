**2.1 Perspectiva del Producto**

A continuación, se presenta el diagrama de contexto del SGTL (Sistema de Gestión de Turnos en Laboratorios), el cual muestra la relación entre el sistema y los principales actores externos que interactúan con él.

En este diagrama se puede observar cómo los Administradores, Profesores y Estudiantes realizan sus acciones dentro del sistema, tales como reservar equipos o espacios, modificar horarios, consultar disponibilidad, o gestionar el mantenimiento de los recursos. También se incluyen las conexiones con elementos externos como la base de datos institucional, que almacena la información de los usuarios y las reservas, y el servidor de correo electrónico, encargado de enviar las notificaciones automáticas de confirmación o recordatorio.

<p align="center">
  <img width="781" height="531" alt="diagramaproducto drawio" src="https://github.com/user-attachments/assets/bc1da77c-2c6d-40f9-b313-0a83ad18ad45" />
</p>

Este diagrama permite comprender de manera general las interacciones entre los usuarios y el sistema, así como el flujo básico de información que ocurre entre los diferentes actores, tal como se muestra en la siguiente figura.

---

**2.2 Funciones del Producto**

A continuación, se presenta el diagrama de clases del Sistema de Gestión de Turnos en Laboratorios (SGTL).
Este diagrama muestra las principales clases, sus atributos, métodos y las relaciones entre ellas, permitiendo comprender la estructura lógica y la forma en que los diferentes componentes del sistema interactúan entre sí.

En este modelo, se representan las clases principales como Usuario, Administrador, Profesor, Estudiante, Reserva, Laboratorio, Equipo, Notificación y Historial.
Cada clase tiene un conjunto de atributos y operaciones que reflejan las funciones descritas en los requerimientos del sistema.

El propósito del diagrama es proporcionar una visión general del diseño orientado a objetos del sistema, donde cada clase desempeña un papel fundamental en la gestión de reservas y turnos.

Las relaciones entre las clases permiten definir cómo se comunican los distintos módulos, por ejemplo:

* Los usuarios pueden crear, modificar o cancelar reservas.

* El administrador gestiona laboratorios, equipos y horarios.

* El sistema genera notificaciones automáticas y mantiene un historial de las acciones realizadas.

<p align="center">
  <<img width="1536" height="1024" alt="2ddca5b9-89b9-450d-8099-91ec380f00f9" src="https://github.com/user-attachments/assets/68e66918-6358-4545-bf40-f9da106d97e1" />>
</p>

Este modelo facilita la comprensión de la estructura interna del SGTL y servirá como base para el diseño e implementación del sistema, como se muestra en la siguiente figura.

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

* **Sistema operativo:** Windows 11 o Linux Ubuntu 20.04 o superior.
* **Procesador:** Intel Core i3 (2.0 GHz), equivalente o superior.
* **Memoria RAM:** 4 GB mínimo.
* **Almacenamiento:** 1 GB libre.
* **Pantalla:** Resolución mínima de 1366x768 píxeles.

---

**2.5 Restricciones de Diseño e Implementación**

El desarrollo del Sistema de Gestión de Turnos en Laboratorios (SGTL) está condicionado por ciertas restricciones de diseño e implementación establecidas en los lineamientos del proyecto.
El sistema será desarrollado utilizando el lenguaje de programación Python, junto con el framework Django, que permitirá la creación y administración de la aplicación web de forma estructurada y segura.

Para el almacenamiento de la información, se empleará una base de datos SQLite, elegida por su facilidad de configuración, compatibilidad con Django y portabilidad, lo que facilita la ejecución del sistema tanto en entornos locales como institucionales sin requerir una infraestructura compleja.

---

**2.6 Guía de uso del sistema**

El proyecto incluirá los siguientes documentos para ayudar a los usuarios:

* Manual del usuario: explica cómo ingresar, reservar y modificar turnos.

* Manual del administrador: detalla las funciones de control, mantenimiento y configuración.

* Guía rápida en línea: disponible dentro del sistema, con pasos básicos de uso.

* Todos los documentos estarán disponibles en formato PDF y en línea.

---

**2.7 Suposiciones y Dependencias**

Se asume que el entorno donde se ejecutará el Sistema de Gestión de Turnos en Laboratorios (SGTL) cuenta con los componentes técnicos y configuraciones adecuadas para garantizar su correcto funcionamiento.

La institución o el usuario encargado deberán disponer de Python 3.10 o superior, el framework Django versión 4.x, y una base de datos SQLite integrada para el manejo de la información.

Asimismo, se requiere el uso de un entorno de desarrollo compatible, como Visual Studio Code, configurado con las extensiones necesarias para ejecutar proyectos en Python y Django.

Se considera también la existencia de una conexión a Internet o red local estable, necesaria para el envío de notificaciones automáticas y el acceso remoto al sistema, junto con el uso de un navegador web actualizado (por ejemplo, Google Chrome o Mozilla Firefox) para ingresar a la interfaz del sistema.

Finalmente, se asume que el SGTL operará en un entorno moderno, con soporte activo para sus dependencias, y que los usuarios disponen de los permisos administrativos básicos para instalar componentes y ejecutar el servidor de manera local o institucional.