# Pruebas del ciclo 2

Estas pruebas corresponden al avance que está en `main`.

| Prueba | Cómo correrla | Resultado |
| --- | --- | --- |
| Lógica de NestJS | `npm run test:coverage` | 161 pasaron. 99,71 % de cobertura de sentencias |
| Integración | `npm run test:integration` | 98 pasaron |
| Postman | `npm run test:postman` | 68 peticiones, 150 comprobaciones |
| Navegador | `npm run test:e2e` | 8 recorridos pasaron |

La rúbrica pide mínimo 65 % de cobertura. El resultado actual cubre los módulos de NestJS que ya están en `main`. GitHub Actions también pasó integración, Postman y navegador con la app en Docker. [Ejecución de GitHub Actions](https://github.com/Jfrc72/Roomie/actions/runs/42699212397)

## Postman

Importar la [colección Roomie-Juan](https://github.com/Jfrc72/Roomie/blob/main/postman/Roomie-Juan.postman_collection.json) y correrla en orden con Roomie abierto y una base de pruebas. La colección crea sus propias cuentas y comprueba sesiones, permisos, invitaciones, el cupo del apartamento y los avisos. Usa `http://localhost:3000/api` como `baseUrl`.

Para ver los pasos y la configuración de las demás pruebas, consultar [PRUEBAS.md](https://github.com/Jfrc72/Roomie/blob/main/docs/PRUEBAS.md).
