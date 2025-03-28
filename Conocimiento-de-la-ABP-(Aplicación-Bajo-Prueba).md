# Lenguajes Utilizados

Ghost está escrito principalmente en JavaScript y TypeScript, y se ejecuta sobre Node.js.
El cliente de administración está construido con Ember.js, y el sistema de temas usa Handlebars para la generación de HTML.
Además, Ghost utiliza Bookshelf.js como ORM (basado en Knex), que permite trabajar con bases de datos SQLite y MySQL.

Fuente: 
* [Ghost Introduction](https://ghost.org/docs/introduction/)
* [Repositorio de Codigo](https://github.com/TryGhost/Ghost)

# Arquitectura

Ghost está estructurado como una aplicación web moderna y desacoplada con una arquitectura basada en servicios.
Su arquitectura se divide en tres capas principales:

1. Core API (backend Node.js): expone una API JSON para lectura y administración de contenido.
2. Admin Client (Ember.js SPA): interfaz de administración desacoplada.
3. Front-end Temático (Handlebars): motor de temas para renderizar el sitio web.

La aplicación puede funcionar de forma headless, consumida desde otros front-ends mediante la API.

Fuente:
* [Documentación de la arquitectura de Ghost](https://ghost.org/docs/architecture/)
* [Repositorio de Código](https://github.com/TryGhost/Ghost)

# Patrones de Arquitectura

Ghost utiliza una arquitectura monolítica modular, organizada en componentes con responsabilidades bien separadas.
Se puede clasificar dentro del estilo MVC (Modelo-Vista-Controlador), con las siguientes correspondencias:

* Modelos: definidos con Bookshelf.js.
* Controladores y servicios: gestionan lógica de negocio y llamadas a modelos.
* Vistas: renderizadas en el admin con Ember.js y en el front con Handlebars.

Además, el sistema de eventos, adaptadores y extensibilidad permite aplicar patrones de tipo Service-Oriented Architecture.

# Patrones de Diseño

Ghost implementa múltiples patrones de diseño reconocidos:

* Active Record: en los modelos con Bookshelf.js.
* MVC: para la separación de modelo, lógica de negocio y presentación.
* Observer/Event Emitter: para acciones disparadas por eventos (ej. post publicado).
* Adapter: para almacenamiento (local/S3), email (Mailgun/SMTP), etc.
* Chain of Responsibility: mediante middlewares de Express.
* Singleton: para configuraciones compartidas como config o logger.

Estos patrones mejoran la mantenibilidad, extensibilidad y claridad del sistema.

# Estructura de Directorios

Ghost tiene una estructura clara y modular. Se divide principalmente en dos partes:

* `core/:` código fuente de la aplicación Ghost.
  * `core/server/:` lógica del backend (modelos, servicios, API, frontend, migraciones).
  * `core/admin/:` cliente Ember.js para administración.
  * `core/shared/:` configuraciones, logger, helpers comunes.
  * `core/test/:` pruebas unitarias y funcionales.
* `content/:` contiene los datos persistentes y configurables por el usuario.
  * `content/data/:` base de datos (ej. ghost.db para SQLite).
  * `content/images/:` imágenes subidas.
  * `content/themes/:` temas instalados.
  * `content/logs/:` logs del sistema.
  * `content/adapters/:` adaptadores personalizados.

Esta estructura permite actualizaciones del core sin afectar contenido o personalizaciones.

Fuente:

* [Repositorio Código](https://github.com/TryGhost/Ghost)
* [Estructura oficial de carpetas](https://ghost.org/docs/architecture/#project-structure)