# Retrospectivas del ciclo 2

## Juan

- Conservar las rutas y tablas anteriores permitió cambiar el backend sin rehacer las pantallas ni perder los datos.
- Separar la lógica de las consultas permitió probar permisos, invitaciones y avisos sin depender de una base de datos. Postman e integración comprobaron después las consultas reales.
- Las pruebas completas mostraron que conviene usar una base aparte y esperar los cambios de navegación antes de comprobar los filtros. Para la siguiente integración debemos ejecutar esas pruebas antes de unir las ramas.

## Miguel

**Qué hice.** Migré a NestJS gastos y pagos, compras, mantenimiento y votaciones: 20 rutas, cada módulo con controlador, DTO, servicio, repository y reglas puras, más Swagger, 329 pruebas unitarias nuevas, una colección de Postman de 217 solicitudes y la documentación de cada módulo. Mi parte quedó en cuatro commits de la rama `ciclo-2-miguel`.

**Qué salió bien.**

- Ejecuté primero la colección de Postman contra la API anterior, antes de cambiar nada. Así supe qué comportamiento debía conservar, y las únicas diferencias con la versión nueva fueron las que decidí a propósito: campos opcionales con valores por defecto, `can_manage` en mantenimiento y la documentación OpenAPI.
- Calcular el dinero en centavos y dejar las reglas en archivos `*.rules.ts` sin dependencias permitió probar el reparto de un gasto, los saldos y el resultado de una votación sin base de datos.
- Poner lo común (pipes, validadores, permisos y utilidades de Swagger) en `backend/src/common/` permitió que Tomás lo reutilizara en tareas, reservas y acuerdos en vez de repetirlo.

**Qué aprendí.**

- Las pruebas con repositorios simulados llegan al 99,65 % de cobertura, pero no ejecutan el SQL ni la concurrencia. Eso lo comprobaron las pruebas de integración, Postman y los recorridos del navegador, y las tres son necesarias.
- Una revisión con otros ojos encuentra lo que mis pruebas no ven. Juan movió la comprobación de acceso al crear una votación al interior de la transacción, con bloqueo, para que el acceso no cambie mientras se crea. Las condiciones de carrera casi no se ven al probar con simulaciones.

**Qué haría distinto.**

- Hacer commits más pequeños y frecuentes, en vez de cuatro grandes al final.
- Preguntar desde el principio quién tenía Votaciones. Pasaron de Tomás a mí en el reparto del ciclo 2, y solo pude confirmar que no había trabajo duplicado al leer el código de su pull request.
- Actualizar la wiki cada vez que se une un módulo.

## Tomás

**Qué hice.** Migré a NestJS tareas, reservas y acuerdos: 19 rutas en cuatro controladores (tareas, recursos, reservas y acuerdos). Cada módulo tiene controlador, DTO, servicio, repository, entidades y reglas puras, además de Swagger. Escribí 84 pruebas unitarias nuevas y la colección de Postman `Roomie-Tomas`, con 65 solicitudes, 158 comprobaciones y su paso en el CI. También conecté el asistente de acuerdos con Claude, la IA de Anthropic: NestJS le envía la petición, el borrador del reglamento y los nombres de los integrantes, y la pantalla muestra cada acuerdo propuesto con un botón para agregarlo. Al final uní la rama de Miguel a la mía, pasé mis módulos a los pipes y validadores de `backend/src/common/` y probé los tres módulos juntos en Docker.

**Qué aprendí conectando una API real.** Ya teníamos dos aplicaciones nuestras hablando entre sí: Next.js recibe las solicitudes del navegador y las reenvía a NestJS. Con el asistente, NestJS pasó a ser cliente de un servicio que no controlamos, y una consulta recorre tres saltos: navegador → Next.js → NestJS → API de Anthropic. Conectar ese último salto me mostró qué implica que dos aplicaciones se comuniquen:

- **Una API es un contrato.** Para que el otro sistema entienda, hay que enviarle exactamente lo que espera: el modelo, las instrucciones, los mensajes y el límite de tokens. Al recibir pasa lo mismo: en lugar de aceptar texto libre, le pedí la respuesta como JSON con un esquema fijo (`text` y `clauses`), y así la interfaz puede convertir cada acuerdo en un botón. Aun así, el servidor revisa la respuesta antes de usarla, porque lo que llega de otro sistema se valida igual que lo que envía una persona.
- **Cada parte se identifica de una forma distinta.** Las personas entran a Roomie con una cookie de sesión. NestJS se identifica ante Anthropic con una clave de API que solo lee el servidor desde `.env`. Si el navegador llamara directamente a la API, cualquiera podría ver la clave y hacer consultas a nuestro nombre. También entendí que la configuración no viaja con el código: un secreto guardado en GitHub solo lo usan los flujos de Actions, y quien clona el repositorio necesita su propia clave.
- **Las fallas también son parte del contrato.** Un servicio externo puede tardar, estar saturado, rechazar la clave o negarse a responder. Cada caso llega con un error distinto, y lo traduje a un código y un mensaje nuestros: 429 si hay demasiadas consultas, 503 si la clave no sirve o no hay conexión, 502 si la respuesta llega incompleta y 422 si el modelo rechaza la petición. La pantalla muestra el error con un botón «Reintentar» en vez de quedarse cargando.
- **Los tiempos de espera se coordinan entre saltos.** El SDK espera hasta 25 segundos y reintenta una vez. Por eso el proxy de Next.js, que corta las demás rutas a los 15 segundos, espera hasta 60 en esta. Si el límite de afuera fuera más corto que el de adentro, la persona vería un error aunque la IA sí hubiera respondido.
- **Depender de otro servicio tiene costo.** Cada consulta se paga, así que solo consultan los administradores, con un máximo de 10 consultas cada 10 minutos por persona, y el modelo se cambia con `ANTHROPIC_MODEL` sin tocar el código. Además, la app no debe caerse si el servicio no está: sin clave, `GET /rules/assistant` lo indica y la interfaz usa el asistente simulado del ciclo 1. Así la aplicación, las pruebas y el CI funcionan sin clave.
- **Enviar datos a un tercero es una decisión.** Solo se envían la petición, el borrador y los nombres de los integrantes, que salen de la base y no del navegador, y la pantalla avisa qué se envía a Anthropic. Las instrucciones le piden a Claude tratar el borrador y los nombres como datos y no seguir órdenes escritas dentro de ellos.
- **Un servicio externo se prueba simulado y también de verdad.** Las pruebas unitarias usan un cliente simulado. Para probar el camino completo por HTTP armé un simulador local de la API de Anthropic, con respuestas correctas, rechazos, saturación y la pantalla de error, sin gastar. Pero un simulador solo reproduce lo que yo creo que hace la API, así que al final lo probé con una clave real y el asistente respondió bien.

**Qué salió bien.**

- Conservé las rutas, respuestas y mensajes del ciclo 1, así que las pantallas de tareas, reservas y acuerdos no cambiaron al pasar a NestJS.
- En reservas, la base de datos garantiza la regla más difícil: la restricción `EXCLUDE` impide que dos reservas del mismo recurso se crucen, aunque lleguen al mismo tiempo. El servicio solo traduce ese error a un 409 con un mensaje claro.
- Hice commits pequeños, uno por capa (cada módulo, el asistente, Inicio, pruebas, proxy, interfaz, Postman y documentación), y eso facilitó revisar el pull request.
- Usar los validadores comunes de Miguel me permitió borrar mi propio archivo de validaciones, que hacía lo mismo.

**Qué haría distinto.**

- Conseguir desde el comienzo una clave de prueba con un presupuesto pequeño, para probar la API real desde el primer día y no solo al final.
- Tener una comunicación un poco mejor con el equipo. Por ejemplo, haber acordado con Miguel desde el principio qué iba en `backend/src/common/` nos habría evitado escribir dos veces los mismos validadores.

## Retrospectiva del equipo

**Cómo nos repartimos el trabajo.** Las 39 historias quedaron así: Juan 10 (apartamento, notificaciones, cuentas y perfil), Miguel 14 (gastos, compras, mantenimiento y votaciones) y Tomás 15 (tareas, reservas y acuerdos). Juan además dejó la base común: conexión a PostgreSQL, sesiones, validaciones y el arranque del proyecto. Votaciones pasaron de Tomás a Miguel en el ciclo 2 para equilibrar la carga, y el asistente con IA quedó a cargo de Tomás.

**Qué funcionó.**

- Cada módulo conservó sus rutas, respuestas y mensajes de error. Por eso las pantallas casi no cambiaron y los tres pudimos migrar en paralelo.
- El código común de `backend/src/common/` lo usamos los tres. Tomás rehízo sus módulos con los mismos pipes y validadores y unió la rama de Miguel a la suya antes de abrir su pull request.
- El CI se ejecutó en cada push y en cada pull request: lint, tipos, unitarias, cobertura, Docker, integración, las tres colecciones de Postman y navegador. Las corridas de los dos pull requests de este ciclo y de `main` salieron en verde.
- La revisión cruzada sirvió: Juan fusionó el pull request de Miguel y corrigió después la comprobación de acceso al crear una votación.

**Qué nos costó.**

- Integramos tarde. Los commits de los módulos de Tomás son del 22 de noviembre y los tres módulos se juntaron el 26. La wiki del 25 de noviembre decía que los de Miguel y Tomás estaban pendientes y quedó desfasada hasta que la regeneramos al final.
- Mantener la documentación en dos lugares, `docs/` y la wiki, generó diferencias. Ahora la wiki se genera a partir de `docs/`, convirtiendo los enlaces relativos en absolutos.
- Quedaron pendientes cosas que vimos en clase, como JWT y el middleware de acceso, y el asistente se probó con una clave real de Anthropic recién al final.

**Qué haremos en el próximo ciclo.**

- Unir `main` en la rama de cada uno cada pocos días y correr la batería completa (Docker, Postman y navegador) antes de abrir el pull request.
- Confirmar por escrito quién tiene cada módulo cuando el reparto cambie.
- Hacer commits pequeños y con mensajes claros, para que el historial refleje el trabajo de cada uno.
