# Fandoms App

**Una plataforma para conectar personas a través de sus comunidades y fandoms.**

Fandoms App es una aplicación web full-stack desarrollada como proyecto académico de la **Tecnicatura Universitaria en Programación Informática de la Universidad Nacional de Quilmes (UNQ)**.

La plataforma permite participar en comunidades organizadas en canales y subcanales, compartir publicaciones, interactuar con otros usuarios y solicitar la creación de nuevos espacios. También incorpora herramientas de moderación y administración mediante un sistema de roles.

El proyecto fue desarrollado utilizando TypeScript y tecnologías del ecosistema JavaScript, con una arquitectura cliente-servidor y una API REST.

---

## Capturas de pantalla

### Inicio de sesión

![Inicio de sesión](images/login.png)

### Panel de usuario

![Panel principal del usuario](images/user_dashboard.png)

### Perfil de usuario

![Perfil de usuario](images/user_profile.png)

### Exploración de comunidades

![Exploración de canales](images/explore_channels.png)

### Canales seguidos

![Canales seguidos](images/followed_channels.png)

### Solicitudes de creación de canales

![Gestión de solicitudes de canales](images/channel_requests.png)

### Panel de moderación

![Panel de moderación](images/mod_panel.png)

### Gestión de reportes

![Gestión de reportes](images/reports.png)

---

## Funcionalidades

### Autenticación y usuarios

- Registro e inicio de sesión mediante correo electrónico y contraseña.
- Autenticación mediante cuenta de Google.
- Gestión y edición del perfil de usuario.
- Actualización de avatar y biografía.
- Búsqueda de usuarios.
- Sistema de seguidores y seguidos.

### Canales y comunidades

- Organización de comunidades mediante canales principales y subcanales.
- Exploración de canales disponibles.
- Seguimiento y abandono de canales.
- Visualización de los canales seguidos.
- Solicitud de creación de nuevos canales y subcanales.
- Aprobación y rechazo de solicitudes por parte del personal autorizado.

### Publicaciones e interacción

- Creación de publicaciones dentro de los canales.
- Publicaciones con texto e imágenes.
- Edición y eliminación de publicaciones propias.
- Comentarios y respuestas anidadas.
- Visualización de publicaciones dentro de cada comunidad.

### Moderación y administración

- Sistema de reportes.
- Panel de moderación para revisar y gestionar reportes.
- Resolución o rechazo de reportes.
- Gestión de solicitudes de creación de canales.
- Eliminación de publicaciones por parte del personal autorizado.
- Administración de roles de usuario.
- Paneles diferenciados según el rol.

---

## Roles de usuario

La aplicación cuenta con tres roles globales:

| Rol | Descripción |
|---|---|
| **Usuario** | Puede interactuar con las comunidades, publicar, comentar, seguir usuarios y canales, y enviar solicitudes de creación de canales. |
| **Moderador** | Cuenta con herramientas de moderación y gestión de solicitudes, además de las funcionalidades correspondientes a su nivel de acceso. |
| **Administrador** | Tiene acceso a las funcionalidades administrativas, incluida la gestión de roles y los paneles correspondientes. |

El acceso a las funcionalidades está controlado mediante autenticación y autorización en el backend.

---

## Tecnologías utilizadas

### Lenguaje

- TypeScript

### Frontend

- React
- Vite
- Tailwind CSS
- Firebase Authentication

### Backend

- Node.js
- NestJS
- Prisma ORM
- Firebase Admin SDK
- Cloudinary

### Base de datos e infraestructura

- PostgreSQL 16
- Docker Compose

### Herramientas de desarrollo

- Git y GitHub
- Postman
- DBeaver

---

## Arquitectura del sistema

Fandoms App utiliza una arquitectura cliente-servidor compuesta por un frontend, un backend y una base de datos relacional.

El frontend, desarrollado con React y Vite, se comunica con el backend mediante una API REST sobre HTTP.

La autenticación de usuarios se realiza mediante Firebase Authentication. El frontend obtiene los tokens de autenticación y los envía al backend, donde Firebase Admin SDK se encarga de verificar su validez.

El backend está desarrollado con NestJS y utiliza Prisma ORM para interactuar con PostgreSQL 16. Además, integra Cloudinary para gestionar el almacenamiento y la recuperación de imágenes.

La base de datos PostgreSQL se ejecuta en un contenedor administrado mediante Docker Compose.

![Arquitectura del sistema](images/architecture.png)

### Componentes principales

- **Frontend:** interfaz de usuario desarrollada con React, TypeScript y Vite.
- **Backend:** API REST implementada con NestJS.
- **Autenticación:** Firebase Authentication y Firebase Admin SDK.
- **Persistencia:** PostgreSQL 16, gestionado mediante Prisma ORM.
- **Almacenamiento multimedia:** Cloudinary.
- **Contenedores:** Docker Compose para ejecutar PostgreSQL en el entorno local.

---

## Repositorios del proyecto

El proyecto está organizado en repositorios independientes para el frontend, el backend y la documentación general.

| Repositorio | Contenido |
|---|---|
| **Documentación (fandoms-docs)** | Presentación general, documentación, arquitectura y capturas de pantalla. |
| **Frontend** | Aplicación cliente desarrollada con React, TypeScript y Vite. |
| **Backend** | API REST desarrollada con NestJS, Prisma y TypeScript. |

### Código fuente

- [**Repositorio del frontend**](https://github.com/fandoms-app/fandoms-frontend)
- [**Repositorio del backend**](https://github.com/fandoms-app/fandoms-backend)

---

## Instalación y ejecución

Para ejecutar Fandoms App en un entorno local, es necesario configurar sus componentes:

1. Configurar y ejecutar PostgreSQL mediante Docker Compose.
2. Instalar las dependencias y configurar las variables de entorno del backend.
3. Instalar las dependencias y configurar las variables de entorno del frontend.
4. Iniciar el backend y el frontend.

Las instrucciones detalladas de instalación, configuración y ejecución se encuentran en los README de cada repositorio.

**Nota:** Firebase y Cloudinary requieren sus propias configuraciones y credenciales. No se incluyen credenciales ni archivos sensibles en los repositorios.

---

## Estado del proyecto

Fandoms App es un proyecto académico desarrollado como parte de la Tecnicatura Universitaria en Programación Informática de la Universidad Nacional de Quilmes (UNQ).

Actualmente, se encuentra preparado para su ejecución en un entorno local y no cuenta con un despliegue público.
