# API y Docker

## API y base de datos

Los módulos de NestJS tienen controladores para las rutas, servicios para las reglas y repositorios para las consultas. Usamos DTO para validar datos y PostgreSQL, con `pg` y consultas parametrizadas, para guardar cuentas, apartamentos, integrantes, invitaciones, avisos, gastos, compras, mantenimiento, votaciones, tareas, reservas y acuerdos. La lógica que no depende de la base está en archivos `*.rules.ts`.

Las sesiones usan una cookie HttpOnly. El servidor revisa quién pertenece al apartamento y quién puede hacer cambios de administrador. Por ejemplo, no deja quitar al último administrador ni superar ocho integrantes. Los importes se calculan en centavos, las operaciones que cambian saldos o cupos bloquean las filas afectadas y eliminar gastos, compras y reportes se puede deshacer.

Las rutas empiezan por `/api`. Con Roomie abierto, Swagger está en [localhost:3000/api/docs/](http://localhost:3000/api/docs/) y documenta 65 operaciones agrupadas por módulo. Para probar rutas privadas, primero hay que iniciar sesión en Roomie desde el mismo navegador.

- [Lista de rutas](https://github.com/Jfrc72/Roomie/blob/main/docs/API.md)
- [Tablas y reglas de la base de datos](https://github.com/Jfrc72/Roomie/wiki/Base-de-datos)
- [Diagrama del taller de arquitectura](https://github.com/Jfrc72/Roomie/blob/main/docs/taller-arquitectura/UML-Roomie.pdf)
- [Justificaciones técnicas](https://github.com/Jfrc72/Roomie#decisiones-técnicas)

## Asistente con IA

En Acuerdos, el asistente consulta a Claude a través de NestJS. La clave de la API se guarda en `ANTHROPIC_API_KEY` dentro de `.env`, solo la lee el servidor y el navegador nunca la recibe. Sin clave responde el asistente simulado. Solo los administradores pueden consultarlo, con un máximo de 10 consultas cada 10 minutos por persona. Los pasos están en [Despliegue](https://github.com/Jfrc72/Roomie/wiki/Despliegue).

### Prueba con una clave real

Con `ANTHROPIC_API_KEY` configurada, la etiqueta del asistente cambia a «IA con Claude». Le pedimos acuerdos para un apartamento de cuatro personas en el que una trabaja de noche, otra es alérgica y hay un gato. Respondió con una explicación y acuerdos adaptados a ese caso: horario de silencio en la mañana, dónde puede estar el gato, quién limpia la arena y una rotación semanal de limpieza. El asistente simulado no puede dar esa respuesta, porque solo reconoce palabras clave y devuelve textos fijos.

![Respuesta del asistente con una clave real](https://raw.githubusercontent.com/wiki/Jfrc72/Roomie/images/asistente-ia-respuesta.png)

Cada acuerdo tiene un botón «Agregar al borrador». Al usarlo, el acuerdo pasa al texto del reglamento y el botón cambia a «En el borrador».

![Acuerdo propuesto por la IA agregado al borrador](https://raw.githubusercontent.com/wiki/Jfrc72/Roomie/images/asistente-ia-borrador.png)

## Cómo correrlo con Docker

1. Abrir Docker. Si todavía no existe `.env`, copiarlo con `cp .env.example .env`.
2. Poner una contraseña de letras y números en `POSTGRES_PASSWORD` y dejar `APP_URL=http://localhost:3000`.
3. Ejecutar `docker compose up --build -d` desde la carpeta del proyecto y abrir [localhost:3000](http://localhost:3000).

Compose inicia cinco servicios: `db` (PostgreSQL), `migrate` (aplica las migraciones y termina), `api` (NestJS), `web` (Next.js) y `worker` (recordatorios, envíos y cierre de votaciones). El backend y las pantallas van en contenedores separados y solo `web` habla con `api`. Para ver el estado usar `docker compose ps`. Para parar la app conservando los datos usar `docker compose down`.

Los detalles de puertos y cuentas de prueba están en el [README](https://github.com/Jfrc72/Roomie#ejecutar-con-docker).
