# EjemploSeg

Proyecto web desarrollado en Laravel como práctica de creación de aplicaciones con autenticación, modelos, migraciones, controladores, rutas y vistas.

## Autor

Leonor Molina

## Descripción del proyecto

Este proyecto implementa una aplicación básica en Laravel con autenticación mediante Laravel Breeze.  
El sistema permite registrar personas, registrar intereses y asociar varios intereses a una persona mediante una tabla pivote.

También incluye un panel principal o dashboard donde se muestran estadísticas generales del sistema, como el total de personas, intereses y usuarios registrados.

## Funcionalidades implementadas

- Creación del proyecto Laravel.
- Instalación y configuración de Laravel Breeze.
- Sistema de autenticación con registro, inicio de sesión y cierre de sesión.
- Creación del modelo `Persona`.
- Creación del modelo `Interes`.
- Creación de migraciones para las tablas:
  - `personas`
  - `intereses`
  - `interes_persona`
- Relación muchos a muchos entre personas e intereses.
- Controladores para manejar personas, intereses y usuarios.
- Rutas protegidas por autenticación.
- Vista para crear intereses.
- Vista para crear personas.
- Vista para listar usuarios registrados.
- Plantilla principal con menú lateral.
- Dashboard personalizado con estadísticas del sistema.

## Tecnologías utilizadas

- Laravel 13
- Laravel Breeze
- PHP
- Composer
- Node.js
- NPM
- SQLite
- Blade
- Tailwind CSS

## Instalación del proyecto

Clonar el repositorio:

```bash
git clone URL_DEL_REPOSITORIO