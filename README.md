# TuEquilibrio · Sistema de gestión del estudio

[![Pruebas](https://github.com/ManuelRoblero/Evidencia-2.1/actions/workflows/pruebas.yml/badge.svg)](https://github.com/ManuelRoblero/Evidencia-2.1/actions/workflows/pruebas.yml)
![PHP](https://img.shields.io/badge/PHP-8.4-777BB4)
![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20)
![Filament](https://img.shields.io/badge/Filament-4-F59E0B)
![Versión](https://img.shields.io/badge/versión-1.0.0--rc.1-2F7F73)

Aplicación web para administrar el estudio de pilates, yoga y entrenamiento funcional **TuEquilibrio**: clientes, clases, reservaciones, membresías, pagos en mostrador, corte de caja y reportes, desde una plataforma centralizada.

![Escritorio de TuEquilibrio](docs/img/escritorio.jpg)

---

## Tabla de contenidos

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
   - [Descripción](#descripción)
   - [Problema identificado](#problema-identificado)
   - [Solución](#solución)
   - [Arquitectura](#arquitectura)
2. [Requerimientos](#2-requerimientos)
   - [Servidores](#servidores-de-aplicación-web-y-base-de-datos)
   - [Paquetes adicionales](#paquetes-adicionales)
   - [Versiones](#versiones-de-lenguaje-y-herramientas)
3. [Instalación](#3-instalación)
   - [Ambiente de desarrollo](#ambiente-de-desarrollo)
   - [Ejecutar pruebas manualmente](#ejecutar-pruebas-manualmente)
   - [Implementación en producción](#implementación-en-producción)
4. [Configuración](#4-configuración)
   - [Configuración del producto](#configuración-del-producto)
   - [Configuración de los requerimientos](#configuración-de-los-requerimientos)
5. [Uso](#5-uso)
   - [Manual de usuario final (Recepción)](docs/manual-usuario.md)
   - [Manual de usuario administrador](docs/manual-administrador.md)
6. [Contribución](#6-contribución)
   - [Guía de contribución completa](CONTRIBUTING.md)
7. [Roadmap](#7-roadmap)
8. [Producto](#8-producto)

---

## 1. Resumen ejecutivo

### Descripción

TuEquilibrio es una aplicación web de uso interno para el personal del estudio: la dueña (rol **Administrador**) y la recepción (rol **Recepción**). Concentra en un solo lugar la operación diaria:

| Módulo | Qué hace |
|---|---|
| Seguridad | Inicio de sesión, roles y permisos validados en el servidor, contraseñas cifradas |
| Clientes | Alta y edición, clases disponibles, vigencia e historial de reservas y pagos |
| Clases | Disciplinas, instructores y horario semanal |
| Membresías | Paquetes de clases con precio; al cobrarlos se acreditan las clases con vigencia |
| Citas | Reservas con cupo validado, cancelación y pase de lista (check-in) |
| Pagos | Cobro en efectivo, transferencia o tarjeta; cancelación con motivo solo por el Administrador |
| Corte de caja | Total del día por método de pago y por usuario que cobró |
| Reportes | Ingresos por periodo, método y concepto; ocupación por horario y disciplina |

### Problema identificado

A la dueña de TuEquilibrio le gustaría optimizar el control de los pagos de sus alumnos. La operación dependía de WhatsApp, una libreta de reservas y una hoja de cálculo, lo que provocaba:

1. **Reservas desordenadas:** a veces había más personas que lugares en una clase.
2. **Membresías vencidas sin control:** clientes asistían con su paquete agotado.
3. **Pagos difíciles de conciliar:** el corte de caja tomaba tiempo y generaba diferencias.
4. **Sin datos para decidir:** no se sabía qué horarios o disciplinas tenían más ocupación.
5. **Datos personales expuestos:** la información de clientes estaba en una libreta y en un archivo sin contraseña.

### Solución

| Problema | Cómo lo resuelve el sistema |
|---|---|
| Clases sobrevendidas | Cada reserva valida el cupo de la clase; no se puede inscribir al mismo cliente dos veces |
| Membresías vencidas | Saldo de clases con fecha de vigencia; cada reserva descuenta una clase |
| Pagos sin conciliar | Cada cobro queda ligado al cliente y a quien lo cobró; el corte de caja se calcula solo |
| Pagos alterables | Los pagos no se borran: solo el Administrador los cancela, con motivo obligatorio |
| Sin información | Reportes de ingresos, asistencia y ocupación por horario y disciplina |
| Datos expuestos | Acceso con usuario y contraseña cifrada, permisos por rol |

![Diagrama de bloques](docs/img/diagrama-bloques.jpg)

### Arquitectura

Arquitectura cliente-servidor en capas. El navegador se conecta por HTTPS a un servidor web (Nginx), que pasa las peticiones por FastCGI al servidor de aplicación PHP con Laravel. La información se guarda en una base de datos relacional. Un proceso en segundo plano ejecuta las tareas programadas. El código se administra en GitHub y cada cambio se prueba automáticamente con GitHub Actions.

![Arquitectura de la solución](docs/img/arquitectura.jpg)

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| Presentación | Filament 4, Livewire 3, Tailwind CSS 4 | Pantallas, formularios y tablas del panel `/dashboard` |
| Servidor web | Nginx (o Apache) con HTTPS | Recibe peticiones y sirve archivos estáticos |
| Aplicación | PHP 8.4, Laravel 12 | Reglas de negocio, permisos y validaciones |
| Datos | MySQL 8 / PostgreSQL (producción), SQLite (desarrollo) | Clientes, clases, citas, membresías y pagos |
| Segundo plano | Scheduler y colas de Laravel | Recordatorios y limpieza de logs |
| Repositorio e integración continua | GitHub, GitHub Actions | Ramas `master` y `develop`, issues, milestones, pruebas automáticas |

Organización del código:

```
app/
├── Models/              Modelos: Payment, ClassSchedule, Discipline, Instructor, Appointment, UserCredit…
├── Services/            Reglas de negocio: PaymentService (cobros) y ReportService (corte y reportes)
├── Filament/Resources/  Pantallas CRUD: Clients, Payments, Disciplines, Instructors, ClassSchedules, Appointments…
├── Filament/Pages/      Páginas: CashCutPage (corte de caja) y ReportsPage (reportes)
├── Http/Middleware/     Interruptores de fase futura (tienda y portal de clientes)
└── Support/             Features, RoleLabels, colores de marca
config/tuequilibrio.php  Configuración propia del producto
database/migrations/     Estructura de la base de datos
tests/Feature/           Pruebas automatizadas (PHPUnit)
```

---

## 2. Requerimientos

### Servidores de aplicación, web y base de datos

| Componente | Desarrollo | Producción |
|---|---|---|
| Servidor de aplicación | PHP 8.4 (Laravel Herd en Windows/macOS, o `php artisan serve`) | PHP 8.4-FPM |
| Servidor web | Integrado en Herd o en `php artisan serve` | Nginx 1.24+ o Apache 2.4+ con HTTPS |
| Base de datos | SQLite 3 (un archivo, sin servidor) | MySQL 8, MariaDB 10.6+ o PostgreSQL 14+ |
| Tareas programadas | Opcional | `cron` que ejecute `php artisan schedule:run` cada minuto |
| Cola de trabajos | Opcional | `php artisan queue:work` como servicio (supervisor o systemd) |

### Paquetes adicionales

**Extensiones de PHP:** `bcmath`, `ctype`, `curl`, `fileinfo`, `intl`, `mbstring`, `openssl`, `pdo_sqlite` (o `pdo_mysql`/`pdo_pgsql`), `tokenizer`, `xml` y `zip`.

**Dependencias de PHP (Composer):**

| Paquete | Uso |
|---|---|
| `laravel/framework` ^12 | Framework base |
| `filament/filament` ^4 | Panel administrativo, formularios y tablas |
| `spatie/laravel-permission` ^7 | Roles y permisos (Administrador, Recepción, Cliente) |
| `laravel/cashier` ^16 | Pagos en línea con Stripe (fase futura, desactivado) |
| `bugsnag/bugsnag-laravel` ^2 | Reporte de errores (opcional) |
| `secondnetwork/blade-tabler-icons` ^3 | Íconos |
| `phpunit/phpunit` ^11 (desarrollo) | Pruebas automatizadas |

**Dependencias de interfaz (npm):** `vite` 7, `laravel-vite-plugin` 2, `tailwindcss` 4 y `@tailwindcss/vite`.

### Versiones de lenguaje y herramientas

| Herramienta | Versión |
|---|---|
| PHP | 8.4 o superior (el proyecto **no** usa Java) |
| Composer | 2.x |
| Node.js | 20 LTS o superior, con npm 10+ |
| Git | 2.x |
| Navegador | Chrome, Edge, Firefox o Safari actuales |

---

## 3. Instalación

### Ambiente de desarrollo

**Windows o macOS con Laravel Herd (recomendado):**

1. Instala [Laravel Herd](https://herd.laravel.com), que incluye PHP y Composer, y [Node.js LTS](https://nodejs.org).
2. Clona el repositorio dentro de la carpeta de Herd (en Windows, `C:\Users\TU_USUARIO\Herd`):

   ```bash
   git clone https://github.com/ManuelRoblero/Evidencia-2.1.git tuequilibrio
   cd tuequilibrio
   ```

3. Instala las dependencias y prepara el proyecto:

   ```bash
   composer install
   cp .env.example .env                 # Windows (cmd): copy .env.example .env
   php artisan key:generate
   touch database/database.sqlite       # Windows (cmd): type nul > database\database.sqlite
   php artisan migrate
   php artisan db:seed --class=TuEquilibrioDemoSeeder
   npm install
   npm run build
   ```

4. Abre **http://tuequilibrio.test** (Herd) o ejecuta `php artisan serve` y abre **http://127.0.0.1:8000**.

Usuarios de demostración (contraseña `password`):

| Rol | Correo |
|---|---|
| Administrador | `admin@tuequilibrio.test` |
| Recepción | `recepcion@tuequilibrio.test` |

> Si `php artisan serve` muestra *Unable to start curl module* en Windows, usa Herd o este servidor alternativo:
> `php -S 127.0.0.1:8000 -t public vendor/laravel/framework/src/Illuminate/Foundation/resources/server.php`

### Ejecutar pruebas manualmente

El proyecto tiene 20 pruebas automatizadas con PHPUnit (83 verificaciones): 18 del producto en `tests/Feature/TuEquilibrioTest.php` y 2 de ejemplo de Laravel. Las del producto cubren cobros, cancelaciones, corte de caja, horario, check-in, formularios y permisos por rol.

```bash
php artisan test                                   # todas las pruebas
php artisan test --filter=TuEquilibrioTest         # solo las del producto
php artisan test --filter=test_corte_de_caja       # una prueba específica
vendor/bin/phpunit --log-junit junit.xml           # genera el reporte en formato JUnit
```

Las pruebas usan una base de datos SQLite en memoria, así que no modifican tus datos. Las mismas pruebas corren solas en [GitHub Actions](https://github.com/ManuelRoblero/Evidencia-2.1/actions) en cada *push* y *pull request* (archivo `.github/workflows/pruebas.yml`).

**Pruebas manuales sugeridas** (con los datos de demostración):

1. Entra como Recepción, registra un cobro de un paquete y verifica en **Clientes** que se sumaron las clases.
2. Reserva un lugar en una clase y verifica que se descontó una clase.
3. Revisa el **Corte de caja** del día.
4. Entra como Administrador, cancela un pago con motivo y revisa que el corte ya no lo sume.

### Implementación en producción

> Las siguientes guías describen el procedimiento estándar para Laravel. La versión 1 se probó en ambiente local; el despliegue en la nube no se ha realizado todavía.

**Opción A: servidor propio o VPS (Ubuntu con Nginx, PHP-FPM y MySQL)**

```bash
# 1. Paquetes del sistema
sudo apt install nginx mysql-server php8.4-fpm php8.4-{bcmath,curl,intl,mbstring,mysql,xml,zip} composer nodejs npm

# 2. Código y dependencias
cd /var/www && git clone https://github.com/ManuelRoblero/Evidencia-2.1.git tuequilibrio && cd tuequilibrio
composer install --no-dev --optimize-autoloader
npm ci && npm run build
cp .env.example .env && php artisan key:generate
#    Edita .env: APP_ENV=production, APP_DEBUG=false, APP_URL y los datos DB_* de MySQL

# 3. Base de datos y optimización
php artisan migrate --force
php artisan db:seed --class=RolesSeeder --force
php artisan optimize
sudo chown -R www-data:www-data storage bootstrap/cache

# 4. Tareas programadas (crontab -e del usuario www-data)
* * * * * cd /var/www/tuequilibrio && php artisan schedule:run >> /dev/null 2>&1
```

Sitio de Nginx (`/etc/nginx/sites-available/tuequilibrio`):

```nginx
server {
    listen 80;
    server_name tuequilibrio.ejemplo.com;
    root /var/www/tuequilibrio/public;
    index index.php;

    location / { try_files $uri $uri/ /index.php?$query_string; }
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }
    location ~ /\.(?!well-known) { deny all; }
}
```

Activa HTTPS con `sudo certbot --nginx`.

**Opción B: Heroku**

El repositorio incluye un `Procfile` para Heroku.

```bash
heroku create tuequilibrio
heroku buildpacks:add heroku/nodejs
heroku buildpacks:add heroku/php
heroku addons:create heroku-postgresql:essential-0
heroku config:set APP_KEY=$(php artisan key:generate --show) APP_ENV=production APP_DEBUG=false \
    DB_CONNECTION=pgsql LOG_CHANNEL=errorlog SESSION_DRIVER=database CACHE_STORE=database
git push heroku master
heroku run php artisan db:seed --class=RolesSeeder --force
```

El `Procfile` ejecuta las migraciones en cada versión (`release`) y sirve la carpeta `public/` con Nginx y PHP-FPM (`web`). Laravel toma la conexión a PostgreSQL de la variable `DATABASE_URL` que crea Heroku. Heroku es de pago; Railway y Render siguen un procedimiento similar.

---

## 4. Configuración

### Configuración del producto

| Archivo | Qué configura |
|---|---|
| `.env` | Variables del ambiente: nombre, URL, base de datos, correo, interruptores de fase |
| `config/tuequilibrio.php` | Interruptores de fase futura y días de vigencia de las clases |
| `app/Support/FilamentBrandColors.php` | Color principal del panel |
| `app/Providers/Filament/DashboardPanelProvider.php` | Logo, nombre del panel, fondo del inicio de sesión y menú |
| `public/assets/tuequilibrio_logo*.svg` | Logo en modo claro y oscuro |

Variables propias de TuEquilibrio en `.env`:

| Variable | Valor por defecto | Descripción |
|---|---|---|
| `FEATURE_CLIENT_PORTAL` | `false` | Activa la página web y el portal de clientes (fase futura) |
| `FEATURE_STORE` | `false` | Activa la tienda en línea (fase futura) |
| `CREDIT_VALIDITY_DAYS` | `30` | Días de vigencia de las clases al cobrar un paquete |

Configuración desde el panel (rol Administrador):

- **Sucursales:** datos de contacto, cuenta para transferencias, límite de citas por día y horas de clase.
- **Clases:** disciplinas, instructores y horario semanal.
- **Paquetes de clases:** nombre, número de clases y precio.
- **Usuarios:** personal del estudio y su rol.

### Configuración de los requerimientos

| Variable `.env` | Desarrollo | Producción |
|---|---|---|
| `APP_ENV` / `APP_DEBUG` | `local` / `true` | `production` / `false` |
| `APP_URL` | `http://tuequilibrio.test` | `https://tu-dominio` |
| `DB_CONNECTION` | `sqlite` | `mysql` o `pgsql` |
| `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | No aplica con SQLite | Datos del servidor de base de datos |
| `SESSION_DRIVER` / `CACHE_STORE` / `QUEUE_CONNECTION` | `database` | `database` (o `redis` si está disponible) |
| `MAIL_MAILER` | `log` | `smtp` con los datos del proveedor (fase futura) |
| `BCRYPT_ROUNDS` | `12` | `12` |
| `STRIPE_KEY` / `STRIPE_SECRET` | Claves de prueba | Solo si se activa el portal de clientes |

Después de cambiar `.env` en producción, ejecuta `php artisan optimize` para recargar la configuración.

---

## 5. Uso

El sistema se usa desde el navegador en `/dashboard`. Hay dos manuales con capturas, paso a paso:

| Manual | Para quién | Contenido |
|---|---|---|
| [Manual de usuario final](docs/manual-usuario.md) | Recepción | Iniciar sesión, clientes, reservas, check-in, cobros y corte de caja |
| [Manual de usuario administrador](docs/manual-administrador.md) | Dueña / Administrador | Todo lo anterior, más horario, paquetes, cancelación de pagos, reportes, usuarios, sucursales y respaldos |

Permisos por rol:

| Módulo | Administrador | Recepción |
|---|---|---|
| Clientes, citas y check-in | Sí | Sí |
| Registrar cobros y corte de caja | Sí | Sí |
| Disciplinas, instructores y horario | Crea y edita | Solo consulta |
| Paquetes y precios | Sí | No |
| Cancelar pagos | Sí, con motivo | No |
| Reportes | Sí | No |
| Usuarios y sucursales | Sí | No |

---

## 6. Contribución

Las contribuciones siguen el flujo de ramas `develop` → `master` con *pull requests*. La guía completa está en [CONTRIBUTING.md](CONTRIBUTING.md). En resumen:

```bash
# 1. Clonar el repositorio
git clone https://github.com/ManuelRoblero/Evidencia-2.1.git
cd Evidencia-2.1

# 2. Partir de develop actualizado
git checkout develop
git pull origin develop

# 3. Crear una rama para la tarea (nombre corto y descriptivo)
git checkout -b feature/nombre-de-la-tarea

# 4. Hacer los cambios, probarlos y guardarlos
php artisan test
git add .
git commit -m "Agrega exportación de reportes (closes #34)"

# 5. Subir la rama
git push -u origin feature/nombre-de-la-tarea
```

6. En GitHub, abre un **pull request** de tu rama hacia **`develop`** y describe el cambio.
7. Espera a que **GitHub Actions** termine en verde y a la revisión del responsable del proyecto.
8. Cuando se aprueba, se hace **merge** a `develop`. Al cerrar una etapa, `develop` se integra a `master` con otro pull request.

---

## 7. Roadmap

El avance se administra en el [tablero de GitHub Projects](https://github.com/users/ManuelRoblero/projects/2) y en los [milestones](https://github.com/ManuelRoblero/Evidencia-2.1/milestones?state=all).

| Etapa | Estado | Contenido |
|---|---|---|
| **Beta** | Completa (21/21) | Toda la funcionalidad de la versión 1 en `develop` |
| **RC** (Release Candidate) | En curso | Pruebas, integración continua, documentación, respaldos y liberación a `master` |

Pendientes de la versión 1 (RC):

- [Respaldo diario de la base de datos (#6)](https://github.com/ManuelRoblero/Evidencia-2.1/issues/6)
- [Documentación: README, manual de uso y arquitectura (#27)](https://github.com/ManuelRoblero/Evidencia-2.1/issues/27)
- [Liberación RC: integrar develop en master (#28)](https://github.com/ManuelRoblero/Evidencia-2.1/issues/28)

Requerimientos que se implementarán en el futuro (etiqueta `fuera de alcance`):

| Requerimiento | Issue | Estimación |
|---|---|---|
| Página web pública y portal para clientes | [#29](https://github.com/ManuelRoblero/Evidencia-2.1/issues/29) | 16 h |
| Pagos en línea con Stripe | [#30](https://github.com/ManuelRoblero/Evidencia-2.1/issues/30) | 8 h |
| Notificaciones por correo y WhatsApp | [#31](https://github.com/ManuelRoblero/Evidencia-2.1/issues/31) | 8 h |
| Lista de espera automática | [#32](https://github.com/ManuelRoblero/Evidencia-2.1/issues/32) | 6 h |
| Congelar membresías | [#33](https://github.com/ManuelRoblero/Evidencia-2.1/issues/33) | 4 h |
| Exportar reportes a Excel o PDF | [#34](https://github.com/ManuelRoblero/Evidencia-2.1/issues/34) | 4 h |
| Tienda en línea | [#35](https://github.com/ManuelRoblero/Evidencia-2.1/issues/35) | 12 h |
| Facturación electrónica (CFDI) | [#36](https://github.com/ManuelRoblero/Evidencia-2.1/issues/36) | 12 h |

---

## 8. Producto

- **Paquete listo para instalar:** se publica en la sección [Releases](https://github.com/ManuelRoblero/Evidencia-2.1/releases) del repositorio. Incluye las dependencias y la interfaz ya compiladas; es el equivalente en PHP de un archivo WAR/JAR.
- **Video de demostración:** recorrido de 3 minutos por los 11 requerimientos de la fase 1 (R1 a R11) con el sistema funcionando, como Recepción y como Administrador.

---

Proyecto integrador · Taller de Herramientas Tecnológicas · Manuel Roblero
