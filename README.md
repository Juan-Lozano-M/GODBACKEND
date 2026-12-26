# Game of Dreams — API Backend

Backend de Game of Dreams (GOD), una plataforma web de orientación vocacional para estudiantes en Colombia. La API centraliza los usuarios, noticias, testimonios, proyectos, estadísticas y el chatbot de orientación Michael.

![Python](https://img.shields.io/badge/Python_3.12-30363D?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-30363D?style=flat-square&logo=flask&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-30363D?style=flat-square&logo=mysql&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-30363D?style=flat-square&logo=firebase&logoColor=white)

## Documentación

- [Guía técnica del backend](flask-backend/README.md): arquitectura, configuración, instalación local, endpoints y despliegue.
- [Frontend de Game of Dreams](https://github.com/Juan-Lozano-M/GODPROYECTO): interfaz React, capturas de la plataforma y configuración del cliente.

## Servicios

- Flask y SQLAlchemy para la API REST y persistencia en MySQL.
- Firebase Admin para autenticación.
- Cloudinary para imágenes, Flask-Mail para correo y OpenRouter para el chatbot.
- Flask-Migrate/Alembic para las migraciones de base de datos y Gunicorn para el servidor de producción.

El código y las instrucciones completas se encuentran en la carpeta [flask-backend](flask-backend/).
