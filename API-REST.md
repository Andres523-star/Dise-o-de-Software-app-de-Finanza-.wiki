# 🔌 API REST

Base: **http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com** · Documentación interactiva: [Swagger](http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com/swagger-ui/index.html) · Colección Postman: [`misfinanzas-api/postman/`](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/tree/main/misfinanzas-api/postman)

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/tableros/{id}` | Tablero con su balance |
| GET | `/api/tableros/{id}/resumen` | Ingresos, gastos, ahorro y balance del mes |
| POST | `/api/tableros` | Crear tablero |
| POST | `/api/tableros/{id}/miembros` | Invitar a alguien por correo |
| GET/POST | `/api/tableros/{id}/cuentas` | Cuentas y saldos |
| GET/POST | `/api/tableros/{id}/categorias` | Categorías (`?buscar=com`) |
| GET/POST | `/api/tableros/{id}/transacciones` | Listar o registrar ingresos, gastos y ahorros |
| PUT/DELETE | `/api/transacciones/{id}` | Editar o eliminar (recalcula el saldo) |
| GET/POST | `/api/tableros/{id}/presupuestos` | Presupuestos con % consumido |
| POST | `/api/metas/{id}/abonos` | Abonar a una meta de ahorro |
| POST | `/api/cobros/{id}/generar` | Registrar un cobro recurrente |
| GET | `/api/tableros/{id}/notificaciones` | Alertas enviadas |
| GET | `/api/divisas/{base}` · `/api/divisas/convertir` | Tasas de cambio (TRM) |

## Ejemplo: registrar un gasto
```http
POST /api/tableros/tablero-demo/transacciones
Content-Type: application/json

{ "tipo": "EGRESO", "monto": 20000, "categoriaId": "cat-comida", "cuentaId": "cta-nu", "descripcion": "Almuerzo" }
```
Respuesta **201 Created** con la transacción y el nuevo saldo.

## Códigos de error
| Código | Cuándo |
|---|---|
| 400 | Datos inválidos (monto ≤ 0, JSON mal formado) |
| 404 | No se encontró el recurso |
| 422 | Regla de negocio (ej. "No tienes esa cantidad disponible") |
| 503 | La API de divisas no responde |
