**1.1 Propósito**

Este documento define los requisitos funcionales y no funcionales del Sistema de Gestión de Turnos en Laboratorios, diseñado para automatizar las reservas de equipos y espacios en laboratorios de cómputo. El sistema busca optimizar el uso de los recursos, controlar el aforo y permitir una gestión eficiente por parte de los administradores.

---

**1.2 Convenciones**

Los requerimientos están clasificados como:

* REQ-Fxx: Requerimiento funcional.

* REQ-NFxx: Requerimiento no funcional.

---

**1.3 Audiencia y sugerencias de lectura**

 __1.3.1 Este documento está dirigido a:__

* **Desarrolladores:** Implementación del software.

* **Administradores:** Configuración y gestión del sistema.

* **Usuarios (estudiantes, profesores y personal):** Uso cotidiano de reservas.


**1.3.2 Orden de lectura:**

https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2Dan-UCC/wiki/2-Descripcion-General 


---

**1.4 Alcance del producto**

El Sistema de Gestión de Turnos en Laboratorios (SGTL) es una aplicación web desarrollada en Python, utilizando el framework Django y la base de datos SQLite. Su propósito es optimizar la administración del uso de los laboratorios de cómputo dentro de una institución educativa, permitiendo la reserva de equipos o zonas específicas en horarios determinados por parte de estudiantes, profesores y personal administrativo.

El sistema busca automatizar el proceso de reserva, mejorar la gestión del aforo y reducir errores manuales en la asignación de recursos. Además, ofrece registro de actividades sobre el uso de los equipos y turnos, permitiendo la generación de reportes automáticos que facilitan la monitorización y control institucional.

Los administradores podrán gestionar mantenimientos, definir horarios restringidos, aprobar o rechazar reservas y consultar reportes de uso.

Beneficios principales:

* Automatización del proceso de reserva.

* Control eficiente del uso y mantenimiento de los equipos.

* Reducción de conflictos de horarios.

* Generación de reportes automáticos.


---

**1.5 Referencias**

* Wiegers, K. E. (1999). IEEE Software Requirements Specification Template (Versión 1.0). IEEE Computer Society.
* OpenAI. (2023). ChatGPT (Mar 14 version) [Large language model]. https://chat.openai.com/chat
* Anthropic. (2024). Claude 2 (versión X) [Large language model]. https://www.anthropic.com/claude
* Google. (2025). Gemini (versión Flash 2.0) [Large language model]. https://gemini.google.com/
* Visual Paradigm International Ltd. (2025). Visual Paradigm Community Edition (Versión 17.0) [Software]. https://www.visual-paradigm.com/