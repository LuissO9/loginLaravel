# Laboratorio #2 - Customizar el Repositorio del Login de Laravel

## 1. Introducción
Se creó un sistema de autenticación en Laravel con laravel/ui, que incluye login, registro y recuperación de contraseña, aplicando el patrón MVC como primera práctica con el framework.

## 2. Requisitos Previos
PHP 8.2 o superior
Composer 
Servidor web local (WAMP)
Base de datos MySQL
Node.js y NPM
Visual Studio Code

## 3. Instalación y Configuración
Los siguientes comandos fueron ejecutados para configurar el proyecto:
bash
composer require laravel/ui
php artisan ui bootstrap --auth
npm install
npm run dev

## 4. Estructura MVC
Modelos: User.php (gestiona datos de usuarios)
Vistas: login.blade.php, register.blade.php, home.blade.php (con Bootstrap)
Controladores: AuthController, HomeController
Rutas: Definidas en web.php

## 5. Base de Datos
Configuración en archivo .env
Base de datos creada manualmente en phpMyAdmin
Migración ejecutada: php artisan migrate
Tablas creadas: users, password_resets, migrations

## 6. Resultados
<img width="1600" height="802" alt="image" src="https://github.com/user-attachments/assets/4e7f13c2-c11c-419e-a572-75b39f45db48" />
<img width="1600" height="821" alt="image" src="https://github.com/user-attachments/assets/3ccf25c0-8ec1-4ea7-b589-266745f0101c" />
<img width="1600" height="563" alt="image" src="https://github.com/user-attachments/assets/831dcd2d-fe70-450f-8303-c0bde2f45293" />
Autenticación: Sistema de login/registro implementado con éxito
Base de Datos: MySQL configurada y conectada con Laravel
Interfaz Bootstrap: Vistas responsivas integradas correctamente
Servidor: Aplicación ejecutándose en http://localhost:8000

## 7. Dificultades y Soluciones

Problema 1: Versión de PHP incompatible
Descripción: Laravel estaba utilizando una versión anterior de PHP distinta a la requerida.
Solución: Modificar los permisos desde la terminal (CMD) para ajustar la versión de PHP.

Problema 2: Restricciones de PowerShell
Descripción: Al ejecutar npm en PowerShell aparecían restricciones por las políticas de seguridad.
Solución: Cambiar la política de ejecución mediante el comando:
powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

Problema 3: Incompatibilidades con Windows
Descripción: Se generaban errores al usar el comando composer run dev debido a incompatibilidades con Windows.
Solución: Realizar cambios en el script dev dentro del archivo composer.json hasta que funcionó correctamente.

Problema 4: Problemas de permisos en terminales
Descripción: Era necesario alternar constantemente entre la terminal de Visual Studio Code y el CMD debido a errores relacionados con permisos.
Solución: Trabajar de manera combinada en ambas terminales según los inconvenientes presentados.

## 8. Referencias
https://documentacionlaravel.com/docs/11.x
https://learn.microsoft.com/es-es/dotnet/core/diagnostics/debug-stackoverflow?tabs=windows
Chatgpt.com

## 9. Desarrollado por:
Nombre: Luis Ortega
Curso: Ingeniería Web
Instructor: Ing. Irina Fong
Universidad: Universidad Tecnológica de Panamá

## 10. Fecha de Ejecución
Laboratorio realizado: 28 de septiembre de 2025
Fecha de entrega: 29 de septiembre de 2025
