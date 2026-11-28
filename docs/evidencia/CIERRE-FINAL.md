# ROUTB · Entrega de mejoras posteriores a la sustentación

**28 de noviembre de 2026 · Universidad Tecnológica de Bolívar.** El cambio funcional recupera el estado de las solicitudes cuando el pasajero vuelve a la app y se ha perdido un aviso de aceptación. La revisión documental aclara qué se ejecuta en cada dominio y cómo comprobar la versión evaluada.

[Commit de código, pruebas, ADR y diagramas][cambio] · [CI de ese commit][run] · [Repositorio](https://github.com/ISCOUTB/AS_202620_ROUTB)

## Matriz de retroalimentación

Se consolidan las recomendaciones repetidas, conservando ambas fuentes. **S16** corresponde a la [revisión histórica del 23 de noviembre][s16] y **CF** al [corte del 25 de noviembre][corte]. Ambos observaron `master@eb38d11`. La sustentación y la revisión entre pares no tienen comentarios finales individualizados en el material disponible. El [registro del taller](../arc42/11_riesgos_y_deuda_tecnica.md#1141-revisión-entre-pares) cubre hasta S14. Entre el corte del 23 de noviembre (05:00 UTC) y esta revisión del día 28, la consulta pública devolvió seis [comentarios en issues y PR](https://api.github.com/repos/ISCOUTB/AS_202620_ROUTB/issues/comments?since=2026-11-23T05:00:00Z&per_page=100), todos de bots, y cero [comentarios sobre líneas de código](https://api.github.com/repos/ISCOUTB/AS_202620_ROUTB/pulls/comments?since=2026-11-23T05:00:00Z&per_page=100). Estas colecciones no cubren intercambios orales o privados. Las preguntas propuestas por el evaluador se usan como escenarios de contraste.

| Origen y observación | Clasificación | Decisión técnica y evidencia |
|---|---|---|
| CF y S16 · Diferenciar el despliegue móvil, el laboratorio y Flutter Web | Aceptada | Se corrigieron [README](../../README.md), [C4](../c4/context.md) y [arc42 §7](../arc42/07_vista_de_despliegue.md). El descriptor de laboratorio levanta la API. Nginx sirve el cliente web por separado. El destino de sus consultas depende de la URL compilada. [Cambio][cambio] |
| S16 · Representar los componentes que realmente atienden peticiones | Aceptada | C4 nivel 3 sigue los routers montados en [FastAPI](../../backend/app/main.py), incluidos matching y soporte. Se retiraron reputación como módulo y administración como interfaz activa. Una carpeta por sí sola no acredita una ruta pública. [Diagrama y cambio][cambio] |
| S16 · Distinguir el candidato del índice histórico | Aceptada | El [índice S16](SEMANA16.md) conserva las sondas asociadas a `9287f8a` e identifica por separado el [candidato evaluado](https://github.com/ISCOUTB/AS_202620_ROUTB/commit/eb38d11f34fdf647c840072d47fea49df7a845d1) y su [CI histórico](https://github.com/ISCOUTB/AS_202620_ROUTB/actions/runs/45113237913). [Cambio][cambio] |
| S16 · Mostrar qué recupera el pasajero si se pierde el aviso al reiniciar | Aceptada | Al reanudar, [la pantalla](../../frontend/lib/features/passenger/screens/passenger_screen.dart) consulta el estado persistido. La [prueba](../../frontend/test/my_trip_test.dart) pausa la app, cambia la respuesta a aceptada sin push, reanuda y comprueba la consulta inmediata y el fin del sondeo. [ADR 0030](../adr/0030-reconciliacion-al-reanudar.md), [secuencia arc42](../arc42/06_vista_de_ejecucion.md#recuperación-de-una-aceptación-sin-aviso-push) y [commit][cambio]. |
| S16 · Qué cambiaría si se exige entrega durable | Aplazada | Estado de la reserva y entrega del mensaje tienen garantías distintas. Reenviar avisos tras una caída requiere persistir el evento con la transacción, deduplicar y operar un consumidor. El alcance actual exige recuperar el estado del viaje. La condición para retomar esta opción es un requisito de reentrega del aviso. [ADR 0025](../adr/0025-despacho-push-con-background-tasks.md) y [ADR 0030](../adr/0030-reconciliacion-al-reanudar.md). |
| S16 · Hacer navegable el recorrido de aspecto a prueba | Aceptada | Los aspectos 7 y 10 enlazan la decisión, la pantalla, el test de recuperación y la secuencia. [Matriz de aspectos](../aspectos.md) y [commit][cambio]. |
| CF · Clasificar individualmente los hallazgos altos abiertos | Aceptada | Se consultó SonarCloud por impacto y estado en `master`. Las seis decisiones individuales se registran abajo. Se conserva la distinción entre deuda abierta y gate del candidato. [Consulta][sonar] |
| CF y S16 · Registrar URL, hora, disponibilidad y revisión servida | Aceptada | Se identificaron por separado el documento web, su programa JavaScript y la salud de FastAPI. Véase la tabla de comprobaciones. |
| CF y S16 · Acreditar el SHA desplegado y el flujo completo con datos realistas | Aplazada | Asociar una imagen al SHA requiere el registro de despliegue o metadatos verificables de esa imagen. Acreditar la demostración en producción requiere cuentas y viaje de prueba autorizados. Se aportan sondas públicas y [pruebas del flujo en PostgreSQL](../../backend/tests/test_requests_flow.py). |
| CF y S16 · Acreditar el desafío oficialmente asignado y su aceptación | Aplazada | Falta la consigna oficial identificable en SAVIO o en un acta. Elegir por inferencia el escenario S10 o S14 haría imposible verificar la correspondencia. El escenario comprobado en esta entrega es la recuperación de una aceptación sin push. |
| S16 · Comparar rendimiento con carga y datos equivalentes | Aplazada | Los resultados históricos miden tres rondas de 100 peticiones secuenciales con cero viajes desplegados y cinco en local. Para comparar capacidad se necesita el mismo conjunto de datos, concurrencia y política de caché en un entorno de carga autorizado. Se conserva el [registro original](medicion-semana14.md). |
| S16 · Sustentar la carrera por el último cupo | Aceptada | El [caso de aceptación](../../backend/app/modules/requests/application/manage_request.py) delega el descuento condicionado en la base. La suite cubre [aceptaciones simultáneas, retiro y rechazo](../../backend/tests/test_requests_concurrency.py) y [competencia por cupos](../../backend/tests/test_cupos.py). La carrera combinada con cancelación por el conductor es un escenario distinto y queda sin medición específica en este cierre. |
| S16 · Evidenciar revisión cruzada y contribuciones | Aceptada | La retrospectiva enlaza cuatro cambios previos. Siguen sin constar un acta final de pares ni comentarios humanos de revisión técnica suficientes para acreditar C5. Esa valoración corresponde al docente. |

## Inventario de SonarCloud

Consulta pública del 28 de noviembre sobre `ISCOUTB_AS_202620_ROUTB`, rama `master`, incidencias sin resolver de impacto **HIGH o BLOCKER**. La respuesta devolvió seis resultados. El resumen del check del 23 de noviembre contaba incidencias nuevas con otra definición. Esta fotografía posterior no reconstruye retroactivamente el inventario de aquel día. [Consulta reproducible][sonar] · [Check del candidato](https://github.com/ISCOUTB/AS_202620_ROUTB/runs/137490311821).

| Incidencia | Disposición y criterio técnico |
|---|---|
| `AaF1YHmRF0XFUMkHdnay` · complejidad 19 en el prototipo de mensajería | Aplazada. Antes de dividir el consumidor conviene fijar los resultados de cada ruta de reintento y cola de fallidos. El prototipo está aislado del despacho productivo del ADR 0025. |
| `AaF1YHmRF0XFUMkHdnaz` · uso de `logging.exception` en fallo permanente | Rechazada la sustitución automática. Un traceback del proveedor puede exponer contexto del envío. Una futura mejora debe restringir explícitamente los datos registrados y probar su redacción. |
| `AaF1YHmRF0XFUMkHdna0` · uso de `logging.exception` en el otro camino de error | Rechazada la sustitución automática por el mismo límite de privacidad. Conviene verificar por separado la salida de este camino con una excepción que contenga un valor sensible sintético. |
| `AaFpPBEsISbYWHXjZ4Gk` · condicional en `start.sh` | Rechazada la sustitución propuesta para este caso. El operando es la ruta literal `.env` en una prueba unaria de existencia; no intervienen expansiones de variables susceptibles de separación de palabras. |
| `AaEtYsB_BGKHLyXPoYQf` · complejidad 27 en sugerencias | Aplazada. La separación del filtrado y la ordenación requiere fijar con datos reproducibles el resultado ante empates y degradación del proveedor de rutas. |
| `AaEtYsDQBGKHLyXPoYQh` · complejidad 32 al crear solicitudes | Aplazada. Dividir las validaciones exige preservar el orden de errores públicos, el tratamiento de solicitudes activas y los límites de transacción. Se conserva la cobertura de flujo y concurrencia. |

## Verificación y límites

Consultas públicas del **28 de noviembre de 2026, 23:20 UTC**, sin sesión y sin modificar datos.

| Recurso | Resultado | Qué permite comprobar |
|---|---|---|
| [API, salud](https://routb.iscoutb.dev/health) | 200, JSON; `status=ok` | El endpoint atendió la petición. |
| [Cliente, página inicial](https://approutb.iscoutb.dev/) | 200, HTML | El dominio web entregó el documento de entrada. |
| [Cliente, programa Flutter](https://approutb.iscoutb.dev/main.dart.js) | 200, JavaScript | El dominio web entregó el recurso de la aplicación. |

**Regresión del cambio.** [CI ROUTB del commit funcional][run] terminó en verde. Pasaron backend, Flutter y la auditoría de dependencias. En local, `flutter analyze` terminó sin incidencias, `flutter test` pasó 290 pruebas con dos omitidas y el formato Dart comprobó 142 archivos sin diferencias. En un PostgreSQL/PostGIS de pruebas aislado, `pytest -q` pasó 185 pruebas con 15 advertencias. El job de construcción Docker está condicionado a pushes a `master` en el [workflow](../../.github/workflows/ci.yml). La regresión nueva simula la pérdida del aviso desde el cliente con reloj virtual; el [test backend de orden tras commit](../../backend/tests/test_push.py) cubre por separado la persistencia antes del despacho.

## Retrospectiva

**Qué funcionó.** Separar el commit de la reserva del envío FCM permitió recuperar la aceptación con una lectura autenticada. El repositorio ya tenía un doble de la API y un reloj virtual; con ellos se pudo verificar tanto la consulta al reanudar como el cese de consultas tras confirmar el cupo.

**Qué falló.** El código web evolucionó sin que C4 y arc42 acompañaran el despliegue. El índice dejó como referencia un commit anterior al evaluado. Además, un listado vacío en el servicio publicado facilitó comprobar disponibilidad, pero aportó poca evidencia sobre la búsqueda con datos reales.

**Qué haríamos distinto.** Al preparar la siguiente entrega, fijar primero el SHA candidato, hacer el recorrido pasajero–conductor con datos de ensayo autorizados, registrar ambiente y resultados y comprobar que cada caja del diagrama tenga una ruta o artefacto operativo. En cada defecto de sincronización, probar el estado visible del usuario con la notificación perdida.

**Lecciones por integrante.** Síntesis editorial basada en cambios públicos, redactada para el equipo. Cada fila propone una práctica concreta a partir del trabajo registrado.

| Integrante | Evidencia y lección para la siguiente entrega |
|---|---|
| Diego Baron | En la [estrategia de solución](https://github.com/ISCOUTB/AS_202620_ROUTB/commit/467a1b6307ddf11cb7a533e968aadf81f76bb21a), documentar la tecnología explica la elección. Para detectar un diagrama desactualizado, contrastar también cada componente declarado con el router o descriptor que lo pone en servicio. |
| Junior Orozco | El [prototipo de mensajería](https://github.com/ISCOUTB/AS_202620_ROUTB/commit/4c906ebbadf3782972ab8b51b0c690a3c7b17947) permitió explorar reintentos. La próxima decisión debería explicitar desde el inicio qué se pierde si el proceso cae y qué mecanismo puede recuperar el usuario. |
| Keiner Mendivil | La [imagen de Flutter Web](https://github.com/ISCOUTB/AS_202620_ROUTB/commit/3c98a1eeca3af0aed6c5a1c68f144c132b61f602) hizo reproducible el empaquetado. Para defender un despliegue conviene guardar juntos el SHA, el identificador de imagen y una petición por cada dominio en el momento de publicar. |
| Julian Manjarrez | Los [ajustes a las pantallas de pasajero y conductor](https://github.com/ISCOUTB/AS_202620_ROUTB/commit/5363d075d7eef864b683303b9934d7e0ffd6da7c) ilustran un riesgo de interfaz: probar solo la pantalla abierta omite las respuestas que llegan en segundo plano. Añadir al recorrido pausa, cambio de estado remoto y regreso sin FCM. |

[cambio]: https://github.com/ISCOUTB/AS_202620_ROUTB/commit/3685eed172807d115d48bd8a176dccb7d2a9fb6b
[run]: https://github.com/ISCOUTB/AS_202620_ROUTB/actions/runs/46201299501
[s16]: https://github.com/ISCOUTB/AS_202620_feedback/blob/master/revisiones/2026-2/AS_202620_ROUTB/semana-16-final.md
[corte]: https://github.com/ISCOUTB/AS_202620_feedback/blob/master/revisiones/2026-2/AS_202620_ROUTB/corte-final-2026-11-25.md
[sonar]: https://sonarcloud.io/api/issues/search?componentKeys=ISCOUTB_AS_202620_ROUTB&branch=master&resolved=false&impactSeverities=HIGH,BLOCKER&ps=100
