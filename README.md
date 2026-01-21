# comercial-don-jose-backend
proyecto para una casa de cambios

Necesito diseñar un sistema web sencillo para una casa de empeño / préstamos por prenda, que funcionará inicialmente en localhost.

El sistema debe manejar roles de usuario, principalmente:
Administrador
Cajeros

El administrador puede crear usuarios, ver todos los préstamos y reportes, pero no interviene en la operación diaria.

Los cajeros deben poder:
Registrar clientes
Registrar préstamos por prenda
Registrar pagos

El sistema NO debe usar intereses en porcentaje. El interés será un monto fijo en moneda local (Bs) y se ingresará manualmente desde el frontend, ya que depende de oferta y demanda.

Al registrar un préstamo, el cajero debe ingresar:
Cliente
Prenda (tipo y descripción)
Monto prestado
Plazo del préstamo en días (puede ser desde 1 día en adelante)
Monto de interés (digitado manualmente)

El sistema debe calcular automáticamente:
Fecha de vencimiento (fecha inicio + días)
Total a pagar (monto prestado + interés)

Cada préstamo debe guardar:
Usuario que lo registró
Fecha y hora
Estado (Activo, Cancelado, Vencido)

Los préstamos no deben poder eliminarse, solo cambiar de estado o ser anulados por un administrador.

El sistema debe ser simple, claro y seguro, sin reglas complejas, enfocado en la operación diaria de una casa de empeño.

El objetivo es tener un control básico y confiable de préstamos, intereses y vencimientos, no un sistema financiero complejo.

Quiero modelar la base de datos para los modelos y relaciones.
