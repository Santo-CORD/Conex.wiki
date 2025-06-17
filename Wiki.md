📘 Wiki de Conex
🧠 ¿Qué es Conex?

Conex es una plataforma web de comunicación inspirada en redes como "Connectados", enfocada en la interacción en tiempo real, autenticación segura y personalización del usuario. Todo el sistema está construido usando HTML, CSS y JavaScript puro con soporte de LocalStorage, sin necesidad de bases de datos externas.
🎯 Objetivos

    Crear una red de usuarios conectados en un entorno seguro.

    Proporcionar acceso mediante Login y Registro con verificación por Captcha.

    Mostrar un panel personalizado luego de iniciar sesión con opciones como:

        Menú principal

        ChatBot llamado Fox

        Configuración del perfil

        Sección del desarrollador (Santo Cord)

🧱 Tecnologías Usadas

    HTML5 para estructura.

    CSS3 con diseño en tonos azul y negro.

    JavaScript (vanilla) para lógica de:

        Validación de usuario

        Captcha dinámico

        Guardado local con localStorage

        Chatbot Fox (IA básica con respuestas automáticas)

👨‍💻 Estructura de la Aplicación

/Conex
│
├── index.html         # Página principal con login y registro
├── style.css          # Estilos personalizados (azul/negro)
├── script.js          # Lógica de usuarios y chatbot
└── assets/
    └── logos/         # Iconos de GitHub, engranaje, menú, etc.

🤖 ChatBot Fox

Fox es un chatbot integrado con respuestas automáticas predeterminadas. Reconoce frases básicas como:

    "Hola"

    "¿Cómo estás?"

    "Adiós"

Próximamente podrá ser mejorado con IA o conexión a APIs externas.
⚙️ Sección de Configuración

Dentro del panel de usuario, los datos visibles son:

    Usuario registrado

    Contraseña (enmascarada como T....1)

    Opciones para cerrar sesión o editar más adelante

👑 Créditos

    Owner: Santo Cord

    Diseño y desarrollo de interfaz y lógica básica.

🔐 Seguridad

    Login con verificación por Captcha anti-bot.

    Datos guardados en localStorage (no se suben a internet, solo en el navegador del usuario).

    No usa Firebase ni bases de datos externas.

🛠️ En desarrollo futuro

    Integración de autenticación más avanzada.

    Mejora del chatbot con IA real.

    Sistema de temas personalizables.

    Modo oscuro y claro.

    Agregar funciones tipo foro o comunidades.


