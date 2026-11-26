# API y Docker

## API y base de datos

Los módulos de NestJS tienen controladores para las rutas, servicios para las reglas y repositorios para las consultas. Usamos DTO para validar datos y PostgreSQL para guardar cuentas, apartamentos, integrantes, invitaciones y avisos.

Las sesiones usan una cookie HttpOnly. El servidor revisa quién pertenece al apartamento y quién puede hacer cambios de administrador. Por ejemplo, no deja quitar al último administrador ni superar ocho integrantes.

Las rutas empiezan por `/api`. Con Roomie abierto, Swagger está en [localhost:3000/api/docs/](http://localhost:3000/api/docs/). Para probar rutas privadas, primero hay que iniciar sesión en Roomie desde el mismo navegador.

- [Lista de rutas](https://github.com/Jfrc72/Roomie/blob/main/docs/API.md)
- [Tablas y reglas de la base de datos](https://github.com/Jfrc72/Roomie/wiki/Base-de-datos)
- [Diagrama del taller de arquitectura](https://github.com/Jfrc72/Roomie/blob/main/docs/taller-arquitectura/UML-Roomie.pdf)

## Cómo correrlo con Docker

1. Abrir Docker. Si todavía no existe `.env`, copiarlo con `cp .env.example .env`.
2. Poner una contraseña de letras y números en `POSTGRES_PASSWORD` y dejar `APP_URL=http://localhost:3000`.
3. Ejecutar `docker compose up --build -d` desde la carpeta del proyecto y abrir [localhost:3000](http://localhost:3000).

Compose inicia PostgreSQL, aplica las migraciones y luego levanta NestJS, Next.js y el proceso de recordatorios. Para ver el estado usar `docker compose ps`. Para parar la app conservando los datos usar `docker compose down`.

Los detalles de puertos y cuentas de prueba están en el [README](https://github.com/Jfrc72/Roomie#ejecutar-con-docker).
