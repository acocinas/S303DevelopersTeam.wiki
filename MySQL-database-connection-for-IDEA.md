Definiciones de la tabla
players: Almacena información sobre los jugadores que participan en las escape rooms
dificultad: Representa niveles de dificultad (Fácil, Medio, Difícil) con límites de tiempo asociados
rooms: Representa salas de escape con nombres, niveles de dificultad y precios específicos
puzzles: Puzles dentro de las salas que los jugadores deben resolver
pistas: Pistas que pueden ayudar a resolver puzzles o a progresar en una sala
puzzle_clues: Tabla de unión que conecta los puzzles con sus pistas específicas
room_clues: Tabla de unión que conecta las habitaciones con sus pistas generales
materials: Tipos de materiales para los objetos de decoración
decoration_items: Elementos utilizados para decorar y tematizar las salas de escape
room_decoration_items: Tabla de unión que conecta las salas con sus elementos de decoración
ticket_sales: Registros de las compras de entradas realizadas por los jugadores para salas específicas
certificates: Certificados de finalización emitidos a los jugadores cuando completan una sala

Queries for escape room db:

-- Create database
CREATE DATABASE escape_room_db;
USE escape_room_db;

-- Create tables
CREATE TABLE players (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    room_progress INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE difficulty (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    display_name VARCHAR(50) NOT NULL,
    time_limit INT NOT NULL
);

CREATE TABLE rooms (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    difficulty_id INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (difficulty_id) REFERENCES difficulty(id)
);

CREATE TABLE puzzles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    room_id INT NOT NULL,
    description TEXT NOT NULL,
    solution TEXT NOT NULL,
    solved BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (room_id) REFERENCES rooms(id)
);

CREATE TABLE clues (
    id INT PRIMARY KEY AUTO_INCREMENT,
    description TEXT NOT NULL,
    theme VARCHAR(100),
    price DECIMAL(10,2) NOT NULL,
    revealed BOOLEAN DEFAULT FALSE
);

CREATE TABLE puzzle_clues (
    puzzle_id INT NOT NULL,
    clue_id INT NOT NULL,
    PRIMARY KEY (puzzle_id, clue_id),
    FOREIGN KEY (puzzle_id) REFERENCES puzzles(id),
    FOREIGN KEY (clue_id) REFERENCES clues(id)
);

CREATE TABLE room_clues (
    room_id INT NOT NULL,
    clue_id INT NOT NULL,
    PRIMARY KEY (room_id, clue_id),
    FOREIGN KEY (room_id) REFERENCES rooms(id),
    FOREIGN KEY (clue_id) REFERENCES clues(id)
);

CREATE TABLE materials (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    display_name VARCHAR(50) NOT NULL
);

CREATE TABLE decoration_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    material_id INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (material_id) REFERENCES materials(id)
);

CREATE TABLE room_decoration_items (
    room_id INT NOT NULL,
    decoration_item_id INT NOT NULL,
    quantity INT DEFAULT 1,
    PRIMARY KEY (room_id, decoration_item_id),
    FOREIGN KEY (room_id) REFERENCES rooms(id),
    FOREIGN KEY (decoration_item_id) REFERENCES decoration_items(id)
);

CREATE TABLE ticket_sales (
    id INT PRIMARY KEY AUTO_INCREMENT,
    player_id INT NOT NULL,
    room_id INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    sale_date DATETIME NOT NULL,
    FOREIGN KEY (player_id) REFERENCES players(id),
    FOREIGN KEY (room_id) REFERENCES rooms(id)
);

CREATE TABLE certificates (
    id INT PRIMARY KEY AUTO_INCREMENT,
    player_id INT NOT NULL,
    room_name VARCHAR(100) NOT NULL,
    certificate_date DATETIME NOT NULL,
    FOREIGN KEY (player_id) REFERENCES players(id)
);

-- Insert initial data for enums
INSERT INTO difficulty (name, display_name, time_limit) VALUES
    ('EASY', 'Easy', 60),
    ('MEDIUM', 'Medium', 50),
    ('HARD', 'Hard', 45);

INSERT INTO materials (name, display_name) VALUES
    ('WOOD', 'Wood'),
    ('METAL', 'Metal'),
    ('PLASTIC', 'Plastic'),
    ('PAPER', 'Paper'),
    ('GLASS', 'Glass'),
    ('FABRIC', 'Fabric'),
    ('STONE', 'Stone'),
    ('ELECTRONIC', 'Electronic');


Configuración del proyecto en IntelliJ IDEA:
Abre IntelliJ IDEA y navega hasta tu proyecto Escape Room.
Añade el driver MySQL JDBC a tu proyecto:
Accede a "Archivo" → "Estructura del proyecto"
Selecciona "Bibliotecas" en el panel izquierdo
Haz clic en el icono "+" y selecciona "Desde Maven"
Busca "mysql:mysql-connector-java:8.0.33" y haz clic en "Aceptar"
Haz clic en "Aplicar" y "Aceptar"

Crea un archivo de propiedades de base de datos para almacenar la información de conexión:
Crea la estructura de directorios:
Haga clic con el botón derecho del ratón en la raíz del proyecto en IntelliJ
Seleccione "Nuevo" → "Directorio"
Escriba "src/main/resources" (IntelliJ creará toda la ruta)
Haga clic en "Aceptar"
Marque el directorio como Raíz de recursos (Resources Root):
Haz clic con el botón derecho en el directorio "resources" recién creado
Selecciona "Mark Directory as" → "Resources Root"
Esto asegura que IntelliJ lo reconozca como directorio de recursos
Haga clic con el botón derecho del ratón en el directorio de recursos 
Seleccione "Nuevo" → "Archivo"
Nómbrelo "database.properties"
Añada la información de conexión:

db.url=jdbc:mysql://localhost:3306/escape_room?useSSL=false&serverTimezone=UTC
   db.username=[your_username]
   db.password=[your_password]

Configurar la conexión a la base de datos en IntelliJ (Community Edition)
Instalar el plugin Database Navigator:
Accede a "Archivo" → "Configuración" → "Plugins
Busca "Database Navigator" en la pestaña Marketplace
Haz clic en "Instalar" y reinicia el IDE cuando se te solicite

Configura la conexión a la base de datos:
Accede a "Ver" → "Ventanas de herramientas" → "Navegador de BD
" Haz clic en el icono "+" y selecciona "Conexión" → "MySQL" 

Introduce los detalles de la conexión:
Nombre: Escape Room DB
Host: localhost (o la dirección del servidor de base de datos de su equipo)
Puerto: 3306
Base de datos: escape_room
Usuario: Su nombre de usuario asignado
Contraseña: Su contraseña
Haga clic en "Probar" para verificar la conexión
Haga clic en "Aceptar" para guardar.


