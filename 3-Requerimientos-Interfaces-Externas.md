**3.1 Interfaz de usuario**

La interfaz del SGTL será una aplicación web moderna, intuitiva y accesible desde dispositivos móviles y computadores de escritorio.

El diseño priorizará la facilidad de uso, mostrando menús sencillos, navegación clara y validaciones de datos obligatorias.

**Pantallas principales:**

* Inicio de sesión: autenticación mediante carnet institucional y contraseña, con validación de credenciales válidas o inválidas.

* Panel de usuario: vista con reservas activas, posibilidad de hacer nuevas reservas o cancelar/reprogramar, según rol.

* Módulo administrador: opciones visibles solo para usuarios con rol administrador: gestión de laboratorios, equipos, políticas, reportes.

Mensajes de error, confirmación o retroalimentación visual al completar o fallar una acción.

La interfaz será responsiva: se adaptará al tamaño de pantalla de un computador, tablet o teléfono móvil.

---

**3.2 Interfaz de hardware**

El SGTL no requiere conexión con dispositivos de hardware externos.
Todas las operaciones se realizarán mediante la interfaz web y el servidor institucional, que almacenará la información en una base de datos.

---

**3.3 Interfaces de software**

El SGTL interactuará con diversos componentes de software externos para garantizar su funcionamiento correcto.

Componentes principales:

* **Base de datos MySQL o PostgreSQL:** utilizada para almacenar la información de usuarios, reservas, equipos y registros del sistema.

* **Servidor SMTP:** empleado para enviar correos electrónicos automáticos (confirmaciones, recordatorios o notificaciones de mantenimiento).

* **Navegador web:** actúa como cliente a través del cual los usuarios acceden a la aplicación.

---

**3.4 Método de conexión y comunicación**

El SGTL se comunicará con sus componentes internos y externos mediante los siguientes métodos:

* Comunicación cliente-servidor local o remota, a través del protocolo HTTP/HTTPS, manejado por el servidor web.

* Conexión con la base de datos mediante controladores SQL seguros (por ejemplo, el ORM de Django o las bibliotecas de Node.js).

* Envío de correos electrónicos mediante el protocolo SMTP, usando las credenciales institucionales.

* Cifrado de datos mediante TLS/SSL, garantizando la seguridad en la transmisión de información.
