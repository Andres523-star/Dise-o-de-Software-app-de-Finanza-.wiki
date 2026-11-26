# 🏛️ Arquitectura

Arquitectura **en capas** (cliente-servidor + API REST). Cada capa depende solo de **interfaces** de la capa de abajo (bajo acoplamiento).

```
 Navegador (index.html: HTML + CSS + JS)
        │  fetch  →  HTTP / JSON
        ▼
 Controller   (@RestController)   recibe la petición y valida (@Valid)
        ▼
 Service      (@Service)          reglas de negocio (IGestorTransacciones…)
        ▼
 Repository   (Spring Data)       guarda y consulta
        ▼
 MongoDB
```
Adaptadores externos: **TrmApiAdapter** (API de divisas open.er-api.com) y **FcmAdapter** (notificaciones push).

## Flujo: registrar un gasto
1. El usuario elige **– Gasto**, escribe el monto (ej. 20.000), categoría y cuenta, y da **Guardar** (`index.html`).
2. El frontend envía `POST /api/tableros/{id}/transacciones`.
3. **TransaccionController** recibe y valida (`@Positive` en el monto → 400 si es inválido).
4. **GestorTransacciones** usa **TransaccionFactory** para crear un **Egreso**.
5. **Egreso.aplicar(cuenta)** → `Cuenta.verificarFondos()` y resta el saldo (422 si no alcanza).
6. **TransaccionRepository** guarda en MongoDB.
7. **GestorPresupuestos.verificarUmbral()** revisa 80 % / 90 % / 100 % y el **Notificador** crea la alerta.
8. Responde **201 Created** y la pantalla se actualiza.

## Paquetes (misfinanzas-api/src/main/java/com/misfinanzas)
| Paquete | Qué contiene |
|---|---|
| `controller/` | TransaccionController, CuentaController, CategoriaController, PresupuestoController, TableroController, MetaAhorroController, CobroRecurrenteController, NotificacionController, DivisasController, UsuarioController |
| `service/` | Interfaces IGestor… y sus implementaciones Gestor…, Notificador, AnalistaDivisas |
| `repository/` | 9 repositorios MongoRepository (con `@Query` para rangos de fechas) |
| `model/` | Tablero, Cuenta, Categoria, Transaccion (abstracta) → Ingreso / Egreso / Ahorro, Presupuesto, MetaAhorro, Abono, CobroRecurrente, Notificacion, TransaccionFactory, enums |
| `adapter/` | IProveedorDivisas → TrmApiAdapter · IServicioPush → FcmAdapter |
| `dto/` | Solicitudes y respuestas JSON |
| `exception/` | ManejadorGlobalErrores (400, 404, 422, 503) |
| `config/` | DatosDemo (datos de ejemplo) |
| `resources/static/` | `index.html` (frontend web) |
