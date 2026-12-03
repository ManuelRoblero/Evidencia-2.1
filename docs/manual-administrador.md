# Manual de usuario administrador

[← Volver al README](../README.md) · [Manual de Recepción](manual-usuario.md)

Este manual es para la dueña del estudio o quien tenga el rol **Administrador**. El Administrador puede hacer todo lo que hace Recepción (ver el [manual de usuario final](manual-usuario.md)) y además configura el estudio, cancela pagos, consulta reportes y administra usuarios.

## Contenido

1. [Primer arranque](#1-primer-arranque)
2. [Sucursal: horario y cupo](#2-sucursal-horario-y-cupo)
3. [Clases: disciplinas, instructores y horario](#3-clases-disciplinas-instructores-y-horario)
4. [Paquetes de clases y precios](#4-paquetes-de-clases-y-precios)
5. [Cancelar un pago](#5-cancelar-un-pago)
6. [Reportes](#6-reportes)
7. [Usuarios y roles](#7-usuarios-y-roles)
8. [Configuración avanzada](#8-configuración-avanzada)
9. [Respaldos y mantenimiento](#9-respaldos-y-mantenimiento)
10. [Seguridad](#10-seguridad)

---

## 1. Primer arranque

1. Entra con el usuario administrador. Con los datos de demostración es `admin@tuequilibrio.test` / `password`.
2. **Cambia la contraseña de inmediato**: menú **Usuarios**, edita tu usuario y escribe una nueva contraseña.
3. Revisa en este orden: **Sucursal → Disciplinas → Instructores → Horario semanal → Paquetes → Usuarios**.

## 2. Sucursal: horario y cupo

Menú **Administración del Sistema → Sucursales**. Edita la sucursal para definir:

- **Nombre, dirección y WhatsApp** de la sucursal.
- **Cuenta para transferencias** (banco y titular), que Recepción comparte con los clientes.
- **Límite de citas por día**.
- **Programación de clases por día**: las horas en que hay clase cada día de la semana. Se llena sola al guardar el horario semanal.

El cupo por clase es de 5 lugares por defecto (campo `capacity_per_slot` de la sucursal).

## 3. Clases: disciplinas, instructores y horario

Menú **Clases**.

- **Disciplinas:** Pilates, Yoga, Funcional… (nombre, duración en minutos y descripción). Con el interruptor **Activa** puedes ocultar una sin borrarla.
- **Instructores:** nombre completo, teléfono, correo y el interruptor **Activo**.
- **Horario semanal:** cada fila es una clase fija: día, hora, disciplina e instructor. Al guardarla, la hora se agrega al horario de la sucursal y aparece al reservar citas.

![Horario semanal](img/horario.jpg)

## 4. Paquetes de clases y precios

Menú **Membresías → Paquetes de clases**.

![Paquetes de clases](img/paquetes.jpg)

1. Presiona **Crear Paquete de clases** (arriba a la derecha).
2. Escribe el **nombre** (por ejemplo "Paquete 8 clases"), el **número de clases** y el **precio**.
3. Guarda. El paquete aparece de inmediato al registrar cobros.

Cambiar el precio no afecta a los pagos ya registrados.

## 5. Cancelar un pago

Los pagos **no se borran**, para que el corte de caja sea confiable.

1. Menú **Caja → Pagos**.
2. En la fila del pago, botón **Cancelar**.
3. Escribe el **Motivo de la cancelación** (obligatorio) y confirma.

El sistema guarda quién canceló, cuándo y por qué; retira del cliente **solo las clases que no ha usado**, y el pago deja de sumarse en el corte. Un pago cancelado no se puede cancelar dos veces.

## 6. Reportes

Menú **Reportes → Ingresos y ocupación** (solo Administrador).

![Reportes](img/reportes.jpg)

Elige un periodo (desde / hasta) y consulta:

- **Ingresos por método de pago** y **por concepto** (paquetes o clases sueltas).
- **Ingresos por día** en una gráfica de barras.
- **Ocupación por horario**, ordenada de la clase más llena a la menos llena.
- **Reservas por disciplina**.

## 7. Usuarios y roles

Menú **Administración del Sistema → Usuarios**.

| Rol | Para quién | Acceso |
|---|---|---|
| Administrador | Dueña del estudio | Todo |
| Recepción | Personal de mostrador | Clientes, citas, check-in, cobros y corte de caja |
| Cliente | Alumnos | Solo existen como registro; su portal es de una fase futura |

- **Nuevo usuario:** nombre, correo, contraseña, perfil (rol) y sucursal.
- **Cambiar contraseña** a alguien que la olvidó: edita el usuario y escribe una nueva.
- Cuando alguien deja de trabajar en el estudio, **cámbiale la contraseña** o elimina su usuario.

## 8. Configuración avanzada

Estas opciones se cambian en el archivo `.env` del servidor (ver [Configuración en el README](../README.md#4-configuración)). Después de cambiarlas ejecuta `php artisan optimize`.

| Variable | Para qué sirve |
|---|---|
| `CREDIT_VALIDITY_DAYS` | Días de vigencia de las clases de un paquete (30 por defecto) |
| `FEATURE_CLIENT_PORTAL` | Activa la página y portal de clientes (fase futura) |
| `FEATURE_STORE` | Activa la tienda en línea (fase futura) |

Para cambiar el **color** del panel edita `app/Support/FilamentBrandColors.php`; para el **logo**, reemplaza los archivos `public/assets/tuequilibrio_logo.svg` y `tuequilibrio_logo_dark.svg`.

## 9. Respaldos y mantenimiento

- **SQLite (desarrollo o una sola computadora):** copia el archivo `database/database.sqlite` a una memoria USB o a la nube al final del día.
- **MySQL (servidor):** `mysqldump -u USUARIO -p tuequilibrio > respaldo_$(date +%F).sql` programado con `cron`.
- **Actualizar el sistema:**

  ```bash
  git pull origin master
  composer install --no-dev --optimize-autoloader
  npm ci && npm run build
  php artisan migrate --force
  php artisan optimize
  ```

## 10. Seguridad

- Cambia las contraseñas de demostración antes de usar el sistema con datos reales.
- Usa HTTPS en producción y `APP_DEBUG=false`.
- No compartas el archivo `.env`: contiene la clave de la aplicación y los datos de la base de datos.
- Da a cada persona su propio usuario; así cada cobro queda a nombre de quien lo hizo.
