# Manual de usuario final · Recepción

[← Volver al README](../README.md) · [Manual del administrador](manual-administrador.md)

Este manual es para el personal de **Recepción** de TuEquilibrio. Explica las tareas del día a día: atender clientes, reservar clases, pasar lista, cobrar y hacer el corte de caja.

## Contenido

1. [Iniciar sesión](#1-iniciar-sesión)
2. [Escritorio](#2-escritorio)
3. [Clientes](#3-clientes)
4. [Reservar una clase (citas)](#4-reservar-una-clase-citas)
5. [Pasar lista (check-in)](#5-pasar-lista-check-in)
6. [Registrar un cobro](#6-registrar-un-cobro)
7. [Corte de caja](#7-corte-de-caja)
8. [Preguntas frecuentes](#8-preguntas-frecuentes)

---

## 1. Iniciar sesión

1. Abre el navegador y entra a la dirección del sistema (en la computadora del estudio: `http://tuequilibrio.test/dashboard`).
2. Escribe tu **correo** y tu **contraseña** y presiona **Entrar**.
3. Para salir, haz clic en tu nombre (esquina superior derecha) y elige **Cerrar sesión**.

![Inicio de sesión](img/login.jpg)

> Nunca compartas tu contraseña. Cada cobro queda registrado con el nombre de quien lo hizo.

## 2. Escritorio

Es la primera pantalla después de entrar. Muestra un resumen del día y el menú a la izquierda, organizado por grupos: **Operación**, **Caja**, **Clases** y **Membresías**.

![Escritorio](img/escritorio.jpg)

## 3. Clientes

Menú **Operación → Clientes**.

![Lista de clientes](img/clientes.jpg)

- **Buscar:** escribe el nombre, correo o teléfono en el buscador.
- **Dar de alta:** botón **Nuevo cliente**, llena nombre, correo y teléfono, y presiona **Crear**. El sistema no envía correos al cliente.
- **Editar:** haz clic en el cliente y luego en **Editar**.
- **Ver historial:** al abrir un cliente verás sus **clases disponibles**, la **fecha de vigencia**, sus reservas y sus pagos.

![Historial del cliente](img/historial.jpg)

## 4. Reservar una clase (citas)

Menú **Operación → Citas**.

![Citas](img/citas.jpg)

1. Presiona **Crear Cita** (arriba a la derecha).
2. Elige el **Cliente**, la **Fecha** y el **Horario de clase**. Junto a cada hora aparece la clase y el instructor del horario semanal.
3. Presiona **Crear**.

![Nueva cita](img/nueva_cita.jpg)

El sistema revisa automáticamente:

- Que la clase tenga **lugares disponibles** (cupo).
- Que el cliente **no esté inscrito dos veces** en la misma clase.
- Que el cliente tenga **clases disponibles y vigentes**. Cada reserva descuenta una clase.

**Cancelar una reserva:** en la lista de citas, botón **Cancelar**. Puedes marcar **Devolver 1 crédito al cliente** si la cancelación fue con anticipación.

## 5. Pasar lista (check-in)

El botón **Check-In** aparece en la fila de la cita desde **20 minutos antes** de la clase. Presiónalo y elige el **Estado de asistencia**:

- **Cliente llegó:** la cita queda como completada.
- **Cliente no llegó:** se registra la falta y no se hace ningún cobro.
- **Cancelada por empleado.**

Si pasaron más de 30 minutos de la hora de la clase, solo se puede marcar que no llegó o que se canceló.

Si la cita se agendó **sin clases disponibles** (por cobrar al llegar), aparece un aviso en rojo: cobra antes de darle acceso, marca **Confirmo que he cobrado el monto de esta clase** y elige el método de pago. El cobro entra automáticamente al corte de caja del día.

## 6. Registrar un cobro

Menú **Caja → Pagos**, botón **Registrar cobro**.

![Pagos](img/pagos.jpg)

1. Elige el **Cliente**.
2. Elige el **Concepto**: un **Paquete** de clases o una clase suelta.
3. Revisa el **Monto** (se llena con el precio del paquete).
4. Elige el **Método de pago**: efectivo, transferencia o tarjeta.
5. Si es transferencia o tarjeta, escribe la **Referencia / folio**.
6. Presiona **Crear**.

![Registrar cobro](img/cobro.jpg)

Al cobrar un paquete, las clases se suman al cliente con la vigencia configurada (30 días por defecto).

> Recepción **no puede cancelar pagos**. Si hubo un error, avisa al Administrador para que lo cancele con el motivo.

## 7. Corte de caja

Menú **Caja → Corte de caja**.

![Corte de caja](img/corte.jpg)

1. Elige la **fecha** (por defecto es hoy).
2. Revisa el **total del día**, el total **por método de pago** y **por usuario que cobró**.
3. Compara el total en efectivo con el dinero de la caja. Los pagos cancelados no se suman.

## 8. Preguntas frecuentes

| Situación | Qué hacer |
|---|---|
| Olvidé mi contraseña | Pide al Administrador que la cambie desde **Usuarios** |
| No aparece un horario al reservar | El Administrador debe agregarlo en **Clases → Horario semanal** |
| "Sin lugares disponibles" | La clase está llena; ofrece otro horario |
| El cliente no tiene clases | Registra primero el cobro de un paquete |
| Cobré algo por error | Avisa al Administrador para cancelar el pago |
| No veo **Reportes** ni **Paquetes** | Es normal: solo el Administrador tiene acceso |
