# Pruebas del ciclo 2

Estas pruebas corresponden a `main` con los módulos de los tres integrados.

| Prueba | Cómo correrla | Resultado |
| --- | --- | --- |
| Lógica de NestJS | `npm run test:coverage` | 574 pasaron. 99,65 % de cobertura de sentencias, 99,89 % de líneas, 98,48 % de ramas y 99,56 % de funciones |
| Historias | `npm run test:hu` | 100 de Vitest y 574 de Jest. Las 39 historias tienen al menos tres pruebas |
| Integración | `npm run test:integration` | 98 pasaron |
| Postman de Juan | `npm run test:postman` | 73 solicitudes, 163 comprobaciones |
| Postman de Miguel | `npm run test:postman:miguel` | 217 solicitudes, 565 comprobaciones |
| Postman de Tomás | `npm run test:postman:tomas` | 68 solicitudes, 167 comprobaciones |
| Navegador | `npm run test:e2e` | 8 recorridos pasaron |

La rúbrica pide mínimo 65 % de cobertura. La medición incluye todos los servicios y reglas de negocio de NestJS. GitHub Actions revisa lint, tipos, cobertura y compilación. Con la app en Docker, corre las pruebas de integración, Postman y navegador. [Pruebas del último commit en main](https://github.com/Jfrc72/Roomie/actions/runs/46341232378)

## Postman

Las tres colecciones suman 358 solicitudes y 895 comprobaciones. Cubren las 65 operaciones de Swagger, incluyendo el retiro de integrantes y la edición de recursos.

Hay una colección por integrante en [postman/](https://github.com/Jfrc72/Roomie/tree/main/postman). Cada una se importa en Postman y se corre completa y en orden con Roomie abierto y una base de pruebas: crea sus propias cuentas y su apartamento, guarda sus datos en variables, comprueba el código HTTP y la forma de cada respuesta, y al terminar archiva su apartamento y cierra sus cuentas. Usan `http://localhost:3000/api` como `baseUrl` y `http://localhost:3000` como `origin`; no tienen variable `token` porque la sesión va en una cookie `HttpOnly` que guarda Postman.

- [Roomie-Juan](https://github.com/Jfrc72/Roomie/blob/main/postman/Roomie-Juan.postman_collection.json): sesiones, permisos, invitaciones, el cupo del apartamento y los avisos.
- [Roomie-Miguel](https://github.com/Jfrc72/Roomie/blob/main/postman/Roomie-Miguel.postman_collection.json): gastos y pagos, compras, mantenimiento y votaciones. Verifica valores, como que las cuotas sumen el total, los saldos, los contadores y que los recuentos permanezcan ocultos mientras una votación está abierta.
- [Roomie-Tomas](https://github.com/Jfrc72/Roomie/blob/main/postman/Roomie-Tomas.postman_collection.json): tareas, recursos, reservas, reglamento, reportes, el estado y las validaciones del asistente, y permisos de integrantes y visitantes.

La colección de Miguel se ejecutó primero contra la API anterior y pasó todo salvo los casos del contrato nuevo (campos opcionales y documentación OpenAPI). Eso comprobó que NestJS conserva el comportamiento que ya usaban las pantallas.

La colección de Tomás no envía consultas a la IA real, porque el CI corre sin clave. El camino con IA se probó con un simulador local de la API de Anthropic y después con una clave real.

Para ver los pasos y la configuración de las demás pruebas, consultar [PRUEBAS.md](https://github.com/Jfrc72/Roomie/blob/main/docs/PRUEBAS.md).
