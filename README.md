<div align="center">
  <img src="./public/prodhub.png" alt="ProdHub Logo" width="72" />
  <h1>ProdHub — Backend (REST API)</h1>
  <p><a href="#english">English</a> | <a href="#español">Español</a></p>
</div>

<p align="center">
  <img src="./docs/screenshots/prodhub_1.png" alt="ProdHub - Product Catalog" width="49%" />
  <img src="./docs/screenshots/prodhub_2.png" alt="ProdHub - Register Product" width="49%" />
</p>

---

<a name="english"></a>

## English

Backend server and REST API for **ProdHub**, a full-stack product management application built with the PERN stack (PostgreSQL, Express, React, and Node.js).

### What the project does

This repository contains the server-side application responsible for managing a product catalog. The goal of this backend is to provide a clean, reliable REST API that handles all data operations, validates incoming requests, connects to a relational database, and includes automated tests and API documentation.

### Tech Stack

* **Runtime & Framework:** Node.js, Express 5
* **Language:** TypeScript
* **Database & ORM:** PostgreSQL, Sequelize, sequelize-typescript
* **Validation:** express-validator
* **Middleware & Logging:** cors, morgan
* **Utilities & Development Tools:** dotenv, colors, Nodemon, tsx
* **Testing:** Vitest, Supertest, V8 Coverage
* **Documentation:** Swagger (swagger-jsdoc, swagger-ui-express), OpenAPI 3.0

### Roadmap

- [x] Initial server setup with Express, TypeScript, and Nodemon
- [x] Modular routing and HTTP methods (GET, POST, PUT, PATCH, DELETE)
- [x] PostgreSQL database connection with Sequelize and environment variables
- [x] Product database model definition with TypeScript decorators
- [x] Request validation middleware for incoming data
- [x] Complete CRUD controllers and database operations
- [x] Automated API testing and code coverage
- [x] Interactive API documentation with Swagger
- [x] CORS configuration and request logging for frontend integration

### Local Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ThePuchadesProject/prodhub_backend.git
   cd prodhub_backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure your environment variables using the template:
   ```bash
   cp .env.example .env
   ```
   Open `.env` and set your PostgreSQL connection string in `DATABASE_URL`.

4. Start the development server:
   ```bash
   npm run dev
   ```
   The API will run locally at `http://localhost:4000`, and the interactive Swagger documentation will be available at `http://localhost:4000/docs`.

5. Run tests and check code coverage:
   ```bash
   npm test
   npm run test:coverage
   ```

6. Build the TypeScript project:
   ```bash
   npm run build
   ```

---

<a name="español"></a>

## Español

Servidor backend y REST API para **ProdHub**, una aplicación full-stack de administración de productos construida con el stack PERN (PostgreSQL, Express, React y Node.js).

### Qué hace el proyecto

Este repositorio contiene la parte del servidor encargada de gestionar un catálogo de productos. El objetivo de este backend es ofrecer una REST API clara y fiable que gestione las operaciones de datos, valide la información recibida, se conecte a una base de datos relacional e incluya pruebas automatizadas y documentación.

### Tech Stack

* **Entorno y Framework:** Node.js, Express 5
* **Lenguaje:** TypeScript
* **Base de datos y ORM:** PostgreSQL, Sequelize, sequelize-typescript
* **Validación:** express-validator
* **Middleware y Logging:** cors, morgan
* **Utilidades y Herramientas de desarrollo:** dotenv, colors, Nodemon, tsx
* **Testing:** Vitest, Supertest, V8 Coverage
* **Documentación:** Swagger (swagger-jsdoc, swagger-ui-express), OpenAPI 3.0

### Roadmap

- [x] Configuración inicial del servidor con Express, TypeScript y Nodemon
- [x] Enrutamiento modular y métodos HTTP (GET, POST, PUT, PATCH, DELETE)
- [x] Conexión a base de datos PostgreSQL con Sequelize y variables de entorno
- [x] Definición del modelo de productos en base de datos con decoradores de TypeScript
- [x] Middleware de validación de datos de entrada en las peticiones
- [x] Controladores CRUD completos y operaciones en base de datos
- [x] Testing automatizado de endpoints y cobertura de código
- [x] Documentación interactiva de la API con Swagger
- [x] Configuración de CORS y registro de peticiones (logging) para conectar con el frontend

### Instalación local

1. Clona este repositorio:
   ```bash
   git clone https://github.com/ThePuchadesProject/prodhub_backend.git
   cd prodhub_backend
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Configura tus variables de entorno a partir de la plantilla:
   ```bash
   cp .env.example .env
   ```
   Abre el archivo `.env` y añade tu cadena de conexión de PostgreSQL en `DATABASE_URL`.

4. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
   La API estará disponible localmente en `http://localhost:4000` y la documentación interactiva de Swagger en `http://localhost:4000/docs`.

5. Ejecuta los tests y revisa la cobertura de código:
   ```bash
   npm test
   npm run test:coverage
   ```

6. Compila el proyecto TypeScript:
   ```bash
   npm run build
   ```

---

## Author / Autor

* **The Puchades Project** - [thepuchadesproject.com](https://thepuchadesproject.com)
