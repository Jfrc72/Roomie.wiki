# Ciclo 2

En este ciclo mantenemos las pantallas de Next.js y pasamos la API a NestJS por módulos. Seguimos usando las tablas de PostgreSQL del ciclo 1.

## Qué hay en main

| Integrante | Parte | Estado |
| --- | --- | --- |
| Juan | Cuentas, sesiones, apartamentos, integrantes, permisos, Inicio y avisos | Implementado en NestJS |
| Miguel | Gastos, pagos, compras, mantenimiento y votaciones | Pendiente de integrar a NestJS en `main` |
| Tomás | Tareas, reservas, acuerdos, asistente y revisión de Docker | Pendiente de integrar a NestJS en `main` |

Las pantallas de los módulos pendientes siguen usando la API de Next.js. Cuando se integren, hay que conectar Inicio a los servicios de resumen y el proceso de cierre de votaciones a `PollsService`. También queda revisar JWT según lo visto en clase y crear el release `V2.0-Final` al terminar.

## Documentación

- [API, base de datos y Docker](https://github.com/Jfrc72/Roomie/wiki/Ciclo-2-API-y-Docker)
- [Pruebas del ciclo 2](https://github.com/Jfrc72/Roomie/wiki/Ciclo-2-Pruebas)
- [Retrospectivas](https://github.com/Jfrc72/Roomie/wiki/Ciclo-2-Retrospectivas)
- [Historias de usuario](https://github.com/Jfrc72/Roomie/wiki/Historias-de-usuario) y [diseño](https://github.com/Jfrc72/Roomie/wiki/Diseno)
- [Guía para integrar los módulos](https://github.com/Jfrc72/Roomie/blob/main/docs/CICLO-2.md#para-miguel-y-tomás)
