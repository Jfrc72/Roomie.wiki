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

Tomás agrega aquí su retrospectiva individual.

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
- Quedaron pendientes cosas que vimos en clase, como JWT y el middleware de acceso, y probar el asistente con una clave real de Anthropic.

**Qué haremos en el próximo ciclo.**

- Unir `main` en la rama de cada uno cada pocos días y correr la batería completa (Docker, Postman y navegador) antes de abrir el pull request.
- Confirmar por escrito quién tiene cada módulo cuando el reparto cambie.
- Hacer commits pequeños y con mensajes claros, para que el historial refleje el trabajo de cada uno.
