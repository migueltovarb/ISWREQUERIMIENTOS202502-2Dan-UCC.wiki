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
<img width="938" height="267" alt="Paleta de Colores" src="https://github.com/user-attachments/assets/47e1191b-352a-42ec-b74b-d2a7a52c2cc7" />

<img width="933" height="543" alt="Tipografía" src="https://github.com/user-attachments/assets/ec7160f8-b0c4-4b1f-9507-fd730acd18e2" />

<img width="933" height="251" alt="Tablas" src="https://github.com/user-attachments/assets/db6387b1-c609-43ef-a629-9a151de1c4ca" />

<img width="938" height="392" alt="Mensajes y Alertas" src="https://github.com/user-attachments/assets/a55cc89a-1313-412c-a0d9-941a438678e6" />

<img width="653" height="41" alt="Estados" src="https://github.com/user-attachments/assets/570f40cf-4e2a-43cb-b453-55b390fb1d8e" />

<img width="882" height="537" alt="Botones" src="https://github.com/user-attachments/assets/31a19893-ad28-41f3-8be0-c25125673c53" />

<img width="933" height="383" alt="Campos de Formulario" src="https://github.com/user-attachments/assets/2dcf447e-88ca-463d-807d-837edc52d4a9" />

<img width="937" height="475" alt="Ejemplos de Uso en el Sistema" src="https://github.com/user-attachments/assets/d379038a-dec4-4891-956a-e8725a33a299" />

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