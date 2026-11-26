# Retrospectivas del ciclo 2

## Juan

- Conservar las rutas y tablas anteriores permitió cambiar el backend sin rehacer las pantallas ni perder los datos.
- Separar la lógica de las consultas permitió probar permisos, invitaciones y avisos sin depender de una base de datos. Postman e integración comprobaron después las consultas reales.
- Las pruebas completas mostraron que conviene usar una base aparte y esperar los cambios de navegación antes de comprobar los filtros. Para la siguiente integración debemos ejecutar esas pruebas antes de unir las ramas.

## Miguel y Tomás

Queda por agregar la retrospectiva individual de cada uno después de integrar su parte.

## Retrospectiva del equipo

Repartir el trabajo por módulos permitió conservar las pantallas mientras se preparaba la API en NestJS. Compartir la conexión a la base, las sesiones y los permisos deja una base común para los módulos que faltan.

La integración queda como punto por mejorar. Hay que correr Docker, Postman y las pruebas de navegador con todas las partes juntas antes de hacer el release. Queda completar esta reflexión con lo que pasó al integrar los módulos de los tres.
