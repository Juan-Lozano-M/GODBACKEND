# Game of Dreams — Backend

API REST de **Game of Dreams (GOD)**, una plataforma de orientación vocacional para estudiantes en Colombia. Gestiona la autenticación, usuarios, contenido, proyectos, testimonios, estadísticas, archivos y el asistente de orientación Michael.

![Python](https://img.shields.io/badge/Python_3.12-30363D?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-30363D?style=flat-square&logo=flask&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-30363D?style=flat-square&logo=mysql&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-30363D?style=flat-square&logo=firebase&logoColor=white)

Repositorio de la interfaz: [GODPROYECTO — Frontend](https://github.com/Juan-Lozano-M/GODPROYECTO).

## Arquitectura

La API utiliza Flask Blueprints para organizar las rutas por funcionalidad. Los controladores manejan las peticiones, los modelos representan las entidades de la base de datos y SQLAlchemy realiza la persistencia. Flask-Migrate administra los cambios de esquema mediante Alembic.

- **Autenticación:** Firebase Admin SDK y validación de ID tokens de Firebase.
- **Datos:** MySQL, SQLAlchemy y PyMySQL.
- **Contenido multimedia:** Cloudinary para almacenamiento de imágenes.
- **Correo:** Flask-Mail para el formulario de contacto.
- **Chatbot:** integración con OpenRouter para consultas de orientación.
- **Despliegue:** Gunicorn y configuración del servicio web.

## Estructura

~~~text
flask-backend/
├── app/
│   ├── __init__.py         # Factory de Flask, extensiones y Blueprints
│   ├── controllers/        # Lógica de cada funcionalidad
│   ├── models/             # Noticias, usuarios, proyectos, testimonios y visitas
│   ├── routes/             # Rutas REST
│   ├── services/           # Servicio de Cloudinary
│   └── utils/              # Procesamiento de contenido Lexical
├── migrations/             # Migraciones de la base de datos
├── config.py               # Configuración desde variables de entorno
├── app.py                  # Punto de entrada para desarrollo
├── requirements.txt        # Dependencias de Python
├── Procfile                # Inicio con Gunicorn
└── runtime.txt             # Versión de Python
~~~

## Instalación local

**Requisitos:** Python 3.12, Git, MySQL y un proyecto de Firebase. Para las funcionalidades de imágenes, correo y chatbot, configura las cuentas correspondientes.

~~~bash
git clone https://github.com/Juan-Lozano-M/GODBACKEND.git
cd GODBACKEND/flask-backend
python -m venv .venv
~~~

Activa el entorno virtual:

~~~bash
# Windows (CMD)
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
~~~

~~~bash
python -m pip install -r requirements.txt
~~~

Crea una base de datos MySQL y configura un archivo .env en la carpeta flask-backend. Usa tus propias credenciales; los siguientes valores son ejemplos, no credenciales reales:

~~~dotenv
DATABASE_URL=mysql+pymysql://usuario:contrasena@localhost:3306/gameofdreams
SECRET_KEY=tu_clave_secreta
FIREBASE_CREDENTIALS_JSON='{"type":"service_account", "...":"..."}'
~~~

FIREBASE_CREDENTIALS_JSON debe contener el JSON completo y válido de una cuenta de servicio del mismo proyecto Firebase que utiliza el frontend. No publiques este archivo ni sus valores.

### Variables adicionales

| Servicio | Variables |
| --- | --- |
| Firebase | FIREBASE_PROJECT_ID y las variables FIREBASE_API_KEY, FIREBASE_AUTH_DOMAIN, FIREBASE_STORAGE_BUCKET, FIREBASE_MESSAGING_SENDER_ID, FIREBASE_APP_ID, FIREBASE_MEASUREMENT_ID contempladas en config.py |
| Cloudinary | CLOUDINARY_CLOUD_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET |
| Correo | MAIL_SERVER, MAIL_PORT, MAIL_USE_TLS, MAIL_USE_SSL, MAIL_USERNAME, MAIL_PASSWORD, MAIL_DEFAULT_SENDER, ADMIN_EMAIL |
| Chatbot | OPENROUTER_API_KEY |

Aplica las migraciones existentes y arranca la aplicación:

~~~bash
flask --app app:create_app db upgrade
python app.py
~~~

API local: http://127.0.0.1:5000. Configura el cliente Axios del frontend con esta dirección. Revisa la configuración de CORS si utilizas un origen distinto.

## Endpoints principales

| Método | Ruta | Funcionalidad |
| --- | --- | --- |
| POST | /auth/register | Registro de usuario |
| POST | /auth/login | Inicio de sesión y validación de token |
| POST | /auth/request-reset | Recuperación de contraseña |
| GET / PUT | /api/user/profile | Consultar y actualizar perfil |
| PUT | /api/user/interests | Actualizar intereses |
| GET | /api/news/get-news | Listado de noticias |
| GET | /api/news/{slug} | Detalle de una noticia |
| POST | /api/news | Crear noticia |
| GET / POST | /api/projects | Consultar y crear proyectos |
| GET | /api/testimonials | Consultar testimonios |
| POST | /api/testimonials/create | Crear testimonio |
| POST | /api/chatbot/message | Consultar al asistente Michael |
| POST | /api/cloudinary/upload | Cargar archivo |
| GET | /api/stats/dashboard | Estadísticas del panel |
| POST | /api/contact/form | Enviar formulario de contacto |

La definición completa de rutas y métodos se encuentra en app/routes/. Los endpoints protegidos deben recibir un ID token válido de Firebase en la cabecera Authorization.

## Pruebas y despliegue

Para comprobar el servicio localmente, realiza peticiones a la API con Postman o curl y usa un usuario de pruebas en Firebase. Este repositorio no incluye una suite de pruebas automatizadas configurada.

El archivo Procfile define el inicio del servicio mediante Gunicorn:

~~~bash
gunicorn "app:create_app()"
~~~

En producción, configura las variables de entorno desde el proveedor de hosting, aplica las migraciones y utiliza una base de datos persistente. No ejecutes el servidor de desarrollo de Flask con debug habilitado en producción.
