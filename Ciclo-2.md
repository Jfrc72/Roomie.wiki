# Ciclo 2

En este ciclo mantenemos las pantallas de Next.js y pasamos toda la API a NestJS por módulos. Seguimos usando las tablas de PostgreSQL del ciclo 1.

## Qué hay en main

| Integrante | Parte | Estado |
| --- | --- | --- |
| Juan | Cuentas, sesiones, apartamentos, integrantes, permisos, Inicio y avisos | Implementado en NestJS |
| Miguel | Gastos, pagos, compras, mantenimiento y votaciones | Implementado en NestJS |
| Tomás | Tareas, reservas, acuerdos y asistente con IA | Implementado en NestJS |

Con los módulos de los tres en `main`, la API completa está en NestJS: Next.js solo revisa el origen de cada solicitud y la reenvía. Inicio reúne el resumen de gastos, compras, mantenimiento, tareas y reservas, y el proceso de fondo cierra las votaciones vencidas cada 15 segundos. Swagger documenta las 65 operaciones.

El asistente ya se probó con una clave real de Anthropic. Queda pendiente adaptar la autenticación a JWT según lo visto en clase y crear el release `V2.0-Final` cuando el equipo lo apruebe.

## Documentación

- [API, base de datos y Docker](https://github.com/Jfrc72/Roomie/wiki/Ciclo-2-API-y-Docker)
- [Pruebas del ciclo 2](https://github.com/Jfrc72/Roomie/wiki/Ciclo-2-Pruebas)
- [Retrospectivas](https://github.com/Jfrc72/Roomie/wiki/Ciclo-2-Retrospectivas)
- [Historias de usuario](https://github.com/Jfrc72/Roomie/wiki/Historias-de-usuario) y [diseño](https://github.com/Jfrc72/Roomie/wiki/Diseno)
- [Guía para agregar un módulo](https://github.com/Jfrc72/Roomie/blob/main/docs/CICLO-2.md#para-agregar-un-módulo)
