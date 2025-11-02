**3.1 Interfaz de usuario**

La interfaz de usuario del SGTL (Sistema de Gestión de Turnos en Laboratorios) será de tipo web, accesible desde cualquier navegador moderno.
Su diseño estará orientado a la simplicidad y facilidad de uso, mostrando menús y formularios adaptados al rol del usuario (Administrador, Profesor, Personal de Laboratorio o Estudiante).

Contará con botones, tablas de datos, formularios de reserva y paneles visuales para la gestión de equipos, horarios y usuarios.
La interfaz seguirá un estilo limpio y funcional, con colores que representen la identidad institucional.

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

* **API REST:** conexión interna que enlaza el frontend con el backend, garantizando la comunicación entre los módulos del sistema.

---

**3.4 Método de conexión y comunicación**
El SGTL se comunicará con sus componentes internos y externos mediante los siguientes métodos:

* Comunicación cliente-servidor local o remota, a través del protocolo HTTP/HTTPS, manejado por el servidor web.

* Conexión con la base de datos mediante controladores SQL seguros (por ejemplo, el ORM de Django o las bibliotecas de Node.js).

* Envío de correos electrónicos mediante el protocolo SMTP, usando las credenciales institucionales.

* Cifrado de datos mediante TLS/SSL, garantizando la seguridad en la transmisión de información.

Estas conexiones asegurarán que los datos del sistema viajen de forma segura, confiable y en tiempo real, evitando pérdidas o accesos no autorizados.
