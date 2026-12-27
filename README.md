# Agua App: reparto de agua en botellón

App para llevar un negocio de reparto de agua desde el teléfono. Este repositorio es una **vitrina**: explica el proyecto y lo muestra con capturas. El código es privado.

Los nombres, precios, tasa y montos de las capturas son inventados.

## El problema

En un reparto de agua hay que recordar quién pidió, quién pagó, quién quedó debiendo y cuánto se gastó.

## La solución

- Registrar cada entrega en pocos toques.
- Anotar pedidos por día y turno.
- Llevar los fiados y cobrarlos.
- Ver la caja del día: vendido, cobrado, gastos y ganancia.
- Cerrar el día entre el dueño y el repartidor.

## Capturas de pantalla

| Entrega | Fiados | Caja | Historial |
|---|---|---|---|
| <img src="capturas/entrega.webp" width="200" alt="Registrar una entrega"> | <img src="capturas/fiados.webp" width="200" alt="Fiados pendientes"> | <img src="capturas/caja.webp" width="200" alt="Caja del día"> | <img src="capturas/historial.webp" width="200" alt="Historial"> |

## Qué hace además

- Cobros en bolívares, dólares, Zelle o USDT, con la tasa que pone el dueño.
- Control de botellones cargados y los que quedan.
- Fotos de comprobantes de pago.
- Guarda los registros en el teléfono si no hay señal y los sube después.
- Accesos separados para dueño y repartidor.

## Con qué está hecho

| Herramienta | Para qué |
|---|---|
| HTML, CSS y JavaScript | La app |
| Supabase (PostgreSQL) | Base de datos, inicio de sesión, fotos y reglas de seguridad |
| Cloudflare Pages | Publicación |

## Cómo se hizo

Desarrollado con ayuda de asistentes de IA para programar y revisar; las decisiones del producto y las pruebas de uso fueron mías.
