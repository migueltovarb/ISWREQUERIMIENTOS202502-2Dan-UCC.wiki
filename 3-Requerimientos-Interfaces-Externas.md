## 3.1 Interfaz de Usuario  
La interfaz del **Sistema de Gestión de Turnos en Laboratorios (SGTL)** será una aplicación web accesible desde navegadores y dispositivos móviles.  
Su diseño busca ser **intuitivo, claro y adaptable**, orientado a mejorar la experiencia de estudiantes, profesores y administradores.  

**Características principales:**  
- **Inicio de sesión:** autenticación mediante identificación institucional y contraseña.  
- **Panel de usuario (estudiante/profesor):** permite crear, consultar, modificar o cancelar reservas de equipos o laboratorios.  
- **Panel de administrador:** gestión de laboratorios, control de aforo, configuración de políticas, generación de reportes y mantenimiento de equipos.  
- **Diseño responsivo:** compatible con diferentes tamaños de pantalla (teléfonos, tabletas y computadoras).  
- **Mensajes de retroalimentación:** todos los mensajes de confirmación o error se mostrarán con un formato uniforme (colores y tipografía institucional).

<p align="center">
  <img width="1216" height="498" alt="stilo" src="https://github.com/user-attachments/assets/2a659cde-9e0f-4202-baef-3313f4c58d67" />

  <img width="1201" height="552" alt="Tipografia" src="https://github.com/user-attachments/assets/b123f648-59e6-4c5d-bed9-ae3a966a3cde" />

  <img width="1198" height="385" alt="mensajes" src="https://github.com/user-attachments/assets/bcd292d4-7ae5-41c5-990b-4df297d608c9" />

  <img width="1177" height="330" alt="Botones" src="https://github.com/user-attachments/assets/ab252ff8-b5af-4926-9f83-4041df2d7c59" />

  <img width="1182" height="548" alt="confirmaciones" src="https://github.com/user-attachments/assets/fef80448-56fd-496c-b438-112252b215b7" />

  <img width="1186" height="643" alt="detalles" src="https://github.com/user-attachments/assets/fb8a9ad7-c269-43a3-a72c-f07bdbb9343c" />

  <img width="1286" height="932" alt="SGTL" src="https://github.com/user-attachments/assets/1cb37ac6-1c3c-4330-b90f-41a99a710d61" />
</p>

---

## 3.2 Interfaz de Hardware  
El sistema está diseñado para operar sobre el hardware institucional existente, sin requerir componentes especializados.  

**Especificaciones mínimas:**  
- **Cliente:** computadora, laptop, tableta o teléfono inteligente con conexión a Internet.  
- **Servidor:** servidor web institucional con capacidad suficiente para manejar concurrencia, base de datos y notificaciones.  
- **Periféricos:** teclado, ratón o pantalla táctil (según el dispositivo).  
- **Equipos reservables:** computadoras, impresoras 3D, microscopios u otros dispositivos de laboratorio conectados a la red institucional.  
- **Conectividad:** acceso desde red local o Internet, según permisos establecidos por la institución.  

---

## 3.3 Interfaz de Software  
El SGTL se integrará con diversos componentes de software para asegurar su correcto funcionamiento y comunicación entre módulos.  

**Componentes principales:**  
- **Base de datos:** SQLite (por defecto), encargada del almacenamiento de usuarios, reservas, laboratorios y registros históricos.  
- **Framework:** Django (Python), que gestiona la lógica de negocio, vistas, controladores y seguridad.  
- **Servidor de correo electrónico:** SMTP/IMAP para envío de notificaciones automáticas y confirmaciones.  
- **Navegadores compatibles:** Google Chrome, Mozilla Firefox, Microsoft Edge y Safari, versiones con soporte para HTML5 y CSS3.  
- **API REST (futuro):** endpoints para integración con otros sistemas institucionales (por ejemplo, autenticación unificada o gestión académica).  

---

## 3.4 Interfaz de Comunicaciones  
La comunicación entre cliente, servidor y base de datos deberá cumplir con los estándares de seguridad y eficiencia definidos por la institución.  

**Requisitos:**  
- Uso obligatorio del protocolo **HTTPS** para todas las conexiones.  
- Implementación de **TLS 1.2 o superior** en cualquier transmisión de datos sensibles.  
- Uso de **SMTP seguro** para envío de correos electrónicos.  
- **Autenticación y autorización** basadas en roles (estudiante, profesor, administrador).  
- Mantener una **latencia mínima** en las operaciones de reserva, consulta y generación de reportes.  
- Todas las transacciones deberán ser registradas en el **historial del sistema** para garantizar trazabilidad y seguridad.  