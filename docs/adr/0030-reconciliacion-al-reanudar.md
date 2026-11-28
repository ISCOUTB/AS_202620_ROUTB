# ADR 0030 — Consultar las solicitudes al volver al primer plano

**Estado:** aceptado, 28 de noviembre de 2026. Complementa el [ADR 0025](0025-despacho-push-con-background-tasks.md).

## Contexto

El conductor puede aceptar el último cupo con la aplicación del pasajero en segundo plano. La base confirma la reserva antes del despacho a FCM. Si el proceso cae entre ambos pasos, el pasajero conserva la reserva y puede perder el aviso. Hasta este cambio debía esperar al siguiente sondeo al volver a la app.

## Decisión

Al volver al primer plano, la pantalla del pasajero consulta sus solicitudes mediante el repositorio y `GET /requests/me`. La respuesta autenticada gobierna el estado visible. La consulta reutiliza la protección contra peticiones simultáneas. El sondeo de 15 segundos continúa solo con solicitudes activas pendientes y en primer plano.

## Alternativas y consecuencias

Esperar únicamente al temporizador conserva durante un intervalo el estado previo. Consultar al regresar consume una petición adicional, incluso si las solicitudes siguen iguales. Un outbox con consumidor persistente permitiría reintentar el envío, pero requeriría persistencia transaccional, deduplicación y operación de un trabajador. Se aplaza hasta que exista un requisito de entrega durable. La recuperación por REST actualiza el estado del viaje; recuperar el texto de una notificación perdida requeriría otro mecanismo.

[Implementación](../../frontend/lib/features/passenger/screens/passenger_screen.dart) · [Prueba de ciclo de vida](../../frontend/test/my_trip_test.dart) · [Secuencia](../arc42/06_vista_de_ejecucion.md).
