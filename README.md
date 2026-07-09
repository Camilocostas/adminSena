markdown
# AdminSena - Sistema de Gestión de Migraciones

![Laravel](https://img.shields.io/badge/Laravel-12.0-red.svg)
![PHP](https://img.shields.io/badge/PHP-8.2-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Blade](https://img.shields.io/badge/Blade-59%25-orange)
![PHP](https://img.shields.io/badge/PHP-40.4%25-purple)

## 📋 Descripción

**AdminSena** es un sistema de gestión de migraciones para el SENA, diseñado para administrar y controlar eficientemente los procesos migratorios. Desarrollado con **Laravel 12**, esta aplicación proporciona una interfaz robusta y segura para la gestión de datos migratorios.

### ✨ Características Principales

- Gestión completa de procesos migratorios
- Arquitectura moderna basada en Laravel 12
- Sistema de autenticación y autorización
- Migraciones de base de datos optimizadas
- Interfaz responsiva con Blade
- Pruebas automatizadas con PestPHP

## 🚀 Requisitos del Sistema

- **PHP**: ^8.2
- **Composer**: Última versión estable
- **MySQL/MariaDB**: 8.0+
- **Node.js**: 16+ (para assets)
- **NPM** o **Yarn**
- **Docker** (opcional, para Laravel Sail)

## 📦 Instalación

### Opción 1: Instalación Local

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/Camilocostas/adminSena.git
   cd adminSena
Instalar dependencias PHP

bash
composer install
Instalar dependencias JavaScript (si se usan)

bash
npm install && npm run build
Configurar entorno

bash
cp .env.example .env
php artisan key:generate
Configurar base de datos en .env

env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=adminSena
DB_USERNAME=root
DB_PASSWORD=
Ejecutar migraciones

bash
php artisan migrate
Ejecutar servidor de desarrollo

bash
php artisan serve
Opción 2: Usando Laravel Sail (Docker)
Clonar y configurar

bash
git clone https://github.com/Camilocostas/adminSena.git
cd adminSena
cp .env.example .env
Iniciar con Sail

bash
./vendor/bin/sail up -d
Generar key y ejecutar migraciones

bash
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate
Acceder a la aplicación

text
http://localhost
🏗️ Estructura del Proyecto
text
adminSena/
├── app/
│   ├── Http/
│   │   ├── Controllers/    # Controladores principales
│   │   └── Middleware/     # Middlewares personalizados
│   ├── Models/            # Modelos Eloquent
│   └── Providers/         # Proveedores de servicios
├── database/
│   ├── migrations/        # ✅ Migraciones principales
│   ├── seeders/          # Datos de prueba
│   └── factories/        # Fábricas para testing
├── resources/
│   ├── views/            # Vistas Blade (59% del código)
│   └── css/              # Estilos
├── tests/
│   ├── Feature/          # Pruebas de características
│   └── Unit/            # Pruebas unitarias
├── routes/
│   ├── web.php          # Rutas web
│   └── api.php          # Rutas API
└── docker/              # Configuración Docker
🔧 Comandos Útiles
Desarrollo
bash
# Ejecutar servidor de desarrollo
php artisan serve

# Ejecutar pruebas
php artisan test

# Formatear código (Laravel Pint)
./vendor/bin/pint

# Limpiar caché
php artisan cache:clear
php artisan route:clear
php artisan view:clear

# Interacción con base de datos
php artisan tinker
Migraciones
bash
# Ejecutar migraciones
php artisan migrate

# Crear nueva migración
php artisan make:migration nombre_de_la_migracion

# Ejecutar migraciones en producción
php artisan migrate --force

# Revertir última migración
php artisan migrate:rollback
Testing (PestPHP)
bash
# Ejecutar todas las pruebas
php artisan test

# Ejecutar pruebas específicas
php artisan test --filter=NombreTest

# Generar cobertura de pruebas
php artisan test --coverage
🧪 Pruebas
AdminSena utiliza PestPHP para las pruebas automatizadas. Para ejecutar las pruebas:

bash
# Todas las pruebas
./vendor/bin/pest

# Con cobertura
./vendor/bin/pest --coverage

# Modo para desarrolladores
./vendor/bin/pest --colors=always
📊 Gestión de Migraciones
El sistema utiliza migraciones de Laravel para gestionar la estructura de la base de datos. Las principales migraciones se encuentran en database/migrations/ y están organizadas por fechas.

Convenciones de Migraciones
Formato: YYYY_MM_DD_HHmmss_nombre_de_la_migracion.php

Roles: Migraciones estructuradas para SENA

Seeders: Datos de prueba con FakerPHP

🤝 Contribuciones
¡Las contribuciones son bienvenidas!

Fork el repositorio

Crea una rama para tu característica

bash
git checkout -b feature/nueva-caracteristica
Commit tus cambios

bash
git commit -m "Añadir: nueva característica"
Push a la rama

bash
git push origin feature/nueva-caracteristica
Abre un Pull Request

Estándares de Código
Seguir PSR-12

Usar Laravel Pint para formateo

Escribir pruebas con PestPHP

Documentar el código cuando sea necesario

📄 Licencia
Este proyecto está bajo la Licencia MIT. Ver el archivo LICENSE para más detalles.

🛠️ Stack Tecnológico
Tecnología	Versión	Propósito
Laravel	12.0	Framework principal
PHP	^8.2	Lenguaje de programación
Blade	-	Sistema de templates
MySQL	8.0+	Base de datos
PestPHP	^3.8	Pruebas automatizadas
Laravel Sail	^1.41	Entorno Docker
Laravel Pint	^1.24	Formateo de código
FakerPHP	^1.23	Datos de prueba
📝 Notas de Desarrollo
Estado: Activo

Fecha Inicial: 2 de septiembre de 2025

Rama Principal: main

Últimas Actualizaciones: Migraciones activas

📞 Contacto
Repositorio: Camilocostas/adminSena

Issues: GitHub Issues
