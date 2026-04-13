# Edu Integral - Estructura base vacía

Este paquete contiene únicamente la **estructura de carpetas y archivos** del proyecto, con los archivos de código vacíos para que puedas reacomodar todo desde cero sin perder la organización.

## Regla de este paquete
- Todos los archivos del proyecto se dejaron vacíos a propósito.
- El único archivo con contenido es este `README.md`.
- La sentencia SQL se incluye aquí mismo para respetar tu condición de mantener los demás archivos vacíos.

## Árbol de carpetas
```text
edu-integral-esqueleto/
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
├── README.md
├── README_LOCAL.md
├── config/
│   └── database.js
├── db/
│   └── prueba_edu.sql
├── app/
│   ├── controllers/
│   │   ├── AlumnoController.js
│   │   └── DocenteController.js
│   ├── models/
│   │   ├── Alumno.js
│   │   ├── Conexion.js
│   │   └── Tarea.js
│   └── views/
│       ├── alumno/
│       │   └── app_alumno.html
│       ├── docente/
│       │   ├── dashboard.html
│       │   └── detalle_alumno.html
│       └── layouts/
│           └── header.html
└── public/
    ├── index.html
    ├── prototipo_viejo.html.html
    ├── css/
    │   ├── alumno.css
    │   ├── detalle_alumno.css
    │   ├── docente.css
    │   ├── estilos.css
    │   └── login.css
    ├── js/
    │   ├── app.js
    │   └── simulacion.js
    └── img/
        └── logo.png
```

## Contexto de cada carpeta

### `app/`
Contiene la lógica interna del proyecto organizada por patrón MVC básico.

### `app/controllers/`
Aquí van los controladores. Reciben peticiones, validan datos, consultan modelos y responden con HTML o JSON.

### `app/models/`
Aquí va la lógica de acceso a datos. Consultas SQL, conexión, funciones CRUD y operaciones de negocio relacionadas con base de datos.

### `app/views/`
Vistas HTML internas del sistema. Se puede usar para paneles que renderiza el servidor o para prototipos separados por rol.

### `config/`
Configuración general del proyecto. En este caso, la conexión a MySQL y variables reutilizables.

### `db/`
Scripts SQL del proyecto. Aquí debería quedar el archivo principal de creación de base de datos, tablas, relaciones e inserts de prueba.

### `public/`
Archivos públicos del frontend. Lo que Express expone al navegador: HTML, CSS, JS e imágenes.

### `public/css/`
Hojas de estilo separadas por pantalla o módulo.

### `public/js/`
JavaScript del frontend: login, navegación, llamadas `fetch`, simulaciones, DOM, eventos.

### `public/img/`
Recursos gráficos del proyecto.

## Contexto de cada archivo

### Raíz
- `.env.example`: ejemplo de variables de entorno para puerto, host, usuario, contraseña y nombre de la base.
- `.gitignore`: reglas para ignorar archivos temporales, `node_modules`, logs y archivos locales.
- `package.json`: dependencias, scripts (`npm start`, `npm run dev`) y metadatos del proyecto.
- `package-lock.json`: bloqueo exacto de versiones instaladas por npm.
- `server.js`: punto de entrada del backend con Express. Aquí se configuran middleware, rutas, archivos estáticos y arranque del servidor.
- `README.md`: documentación principal del proyecto.
- `README_LOCAL.md`: notas locales para levantar el proyecto en un entorno específico.

### `config/`
- `config/database.js`: crea el pool de conexión a MySQL y expone funciones como prueba de conexión o helpers SQL.

### `db/`
- `db/prueba_edu.sql`: archivo destino para el script de creación de la base de datos.

### `app/controllers/`
- `AlumnoController.js`: endpoints o funciones para panel del alumno, actividades, horarios, avance y entregas.
- `DocenteController.js`: endpoints o funciones para panel del docente, gestión de actividades, alumnos y revisión.

### `app/models/`
- `Alumno.js`: consultas y métodos asociados a alumnos.
- `Conexion.js`: capa de apoyo para abrir o reutilizar conexión a la base.
- `Tarea.js`: consultas y operaciones de actividades, tareas, proyectos, quizzes o lecturas.

### `app/views/alumno/`
- `app_alumno.html`: interfaz principal del alumno.

### `app/views/docente/`
- `dashboard.html`: panel general del docente.
- `detalle_alumno.html`: vista de detalle por alumno para revisar progreso, calificaciones o actividades.

### `app/views/layouts/`
- `header.html`: encabezado reutilizable o parcial de navegación.

### `public/`
- `public/index.html`: pantalla principal o login.
- `public/prototipo_viejo.html.html`: respaldo o prototipo antiguo del frontend.

### `public/css/`
- `alumno.css`: estilos del panel del alumno.
- `detalle_alumno.css`: estilos de la pantalla de detalle de alumno.
- `docente.css`: estilos del panel del docente.
- `estilos.css`: estilos globales compartidos.
- `login.css`: estilos específicos del login o portada.

### `public/js/`
- `app.js`: JS principal del frontend, rutas API, login, renderizado y eventos.
- `simulacion.js`: lógica de pruebas visuales, mocks o simulaciones de comportamiento.

### `public/img/`
- `logo.png`: logo institucional o del sistema.

## Convención recomendada para reconstruir el proyecto
1. Primero define `package.json`.
2. Luego arma `config/database.js`.
3. Después crea `server.js` con Express y rutas estáticas.
4. Construye la base de datos en `db/prueba_edu.sql`.
5. Implementa modelos.
6. Implementa controladores.
7. Reconstruye `public/index.html`, CSS y JS.
8. Finalmente conecta login, panel alumno y panel docente.

## Sentencia SQL base recomendada

> Esta propuesta está pensada para un sistema educativo con login, roles, actividades, preguntas, entregas, interacciones y horario.

```sql
DROP DATABASE IF EXISTS prueba_edu;
CREATE DATABASE prueba_edu CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
USE prueba_edu;

CREATE TABLE rol (
    id_rol INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE usuario (
    id_usuario INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(120) NOT NULL,
    correo VARCHAR(120) NULL UNIQUE,
    contrasena VARCHAR(255) NOT NULL,
    id_rol INT NOT NULL,
    fecha_creacion DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_usuario_rol
        FOREIGN KEY (id_rol) REFERENCES rol(id_rol)
);

CREATE TABLE actividad (
    id_actividad INT AUTO_INCREMENT PRIMARY KEY,
    id_maestro INT NOT NULL,
    materia VARCHAR(100) NOT NULL,
    unidad VARCHAR(50) NOT NULL,
    tipo ENUM('quiz', 'proyecto', 'lectura', 'video', 'tarea') NOT NULL,
    nombre_actividad VARCHAR(120) NOT NULL,
    descripcion TEXT NULL,
    dia_semana ENUM('Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes') NOT NULL,
    fecha_publicacion DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    fecha_entrega DATETIME NULL,
    estado ENUM('activa', 'oculta', 'cerrada') NOT NULL DEFAULT 'activa',
    CONSTRAINT fk_actividad_maestro
        FOREIGN KEY (id_maestro) REFERENCES usuario(id_usuario)
);

CREATE TABLE pregunta (
    id_pregunta INT AUTO_INCREMENT PRIMARY KEY,
    id_actividad INT NOT NULL,
    texto_pregunta TEXT NOT NULL,
    opcion_a VARCHAR(255) NOT NULL,
    opcion_b VARCHAR(255) NOT NULL,
    opcion_c VARCHAR(255) NOT NULL,
    opcion_d VARCHAR(255) NOT NULL,
    respuesta_correcta ENUM('A', 'B', 'C', 'D') NOT NULL,
    CONSTRAINT fk_pregunta_actividad
        FOREIGN KEY (id_actividad) REFERENCES actividad(id_actividad)
        ON DELETE CASCADE
);

CREATE TABLE actividad_usuario (
    id_registro INT AUTO_INCREMENT PRIMARY KEY,
    id_usuario INT NOT NULL,
    id_actividad INT NOT NULL,
    estado ENUM('pendiente', 'entregada', 'revisada', 'vencida') NOT NULL DEFAULT 'pendiente',
    calificacion DECIMAL(5,2) DEFAULT NULL,
    fecha_realizacion DATETIME NULL,
    comentario TEXT NULL,
    CONSTRAINT uq_actividad_usuario UNIQUE (id_usuario, id_actividad),
    CONSTRAINT fk_actividad_usuario_usuario
        FOREIGN KEY (id_usuario) REFERENCES usuario(id_usuario)
        ON DELETE CASCADE,
    CONSTRAINT fk_actividad_usuario_actividad
        FOREIGN KEY (id_actividad) REFERENCES actividad(id_actividad)
        ON DELETE CASCADE
);

CREATE TABLE interaccion (
    id_interaccion INT AUTO_INCREMENT PRIMARY KEY,
    id_usuario INT NOT NULL,
    id_actividad INT NOT NULL,
    calificacion DECIMAL(5,2) NOT NULL DEFAULT 0,
    fecha DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_interaccion_usuario
        FOREIGN KEY (id_usuario) REFERENCES usuario(id_usuario)
        ON DELETE CASCADE,
    CONSTRAINT fk_interaccion_actividad
        FOREIGN KEY (id_actividad) REFERENCES actividad(id_actividad)
        ON DELETE CASCADE
);

CREATE TABLE horario (
    id_horario INT AUTO_INCREMENT PRIMARY KEY,
    id_usuario INT NOT NULL,
    dia_semana ENUM('Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes') NOT NULL,
    nombre_materia VARCHAR(100) NOT NULL,
    hora_rango VARCHAR(50) NOT NULL,
    estado ENUM('activa', 'espera', 'terminada') NOT NULL DEFAULT 'espera',
    CONSTRAINT fk_horario_usuario
        FOREIGN KEY (id_usuario) REFERENCES usuario(id_usuario)
        ON DELETE CASCADE
);

INSERT INTO rol (nombre) VALUES
('Maestro'),
('Alumno');
```

## Variables de entorno sugeridas
```env
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=prueba_edu
```

## Dependencias mínimas sugeridas
```json
{
  "name": "edu-integral",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "mysql2": "^3.11.3"
  }
}
```
