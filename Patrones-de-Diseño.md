# 🧩 Patrones de diseño aplicados

## GRASP
| Patrón | Dónde está | Por qué |
|---|---|---|
| **Controlador** | `TransaccionController` y demás controllers | Reciben las peticiones del frontend y delegan al Service |
| **Experto en Información** | `Cuenta.verificarFondos()`, `Presupuesto.porcentajeConsumido()`, `Tablero.calcularBalance()` | La clase que tiene los datos hace el cálculo |
| **Creador** | `CobroRecurrente.generarTransaccion()` | El cobro tiene los datos para crear su transacción |
| **Polimorfismo** | `Transaccion.aplicar()` / `revertir()` en Ingreso, Egreso y Ahorro | Misma llamada, distinto comportamiento (suma, resta, aparta) |
| **Bajo Acoplamiento** | Interfaces `IGestorTransacciones`, `IGestorPresupuestos`… | Los controllers dependen de interfaces, no de clases concretas |
| **Alta Cohesión** | Un Service por tema (GestorCuentas, GestorMetas…) | Cada clase tiene un solo propósito |
| **Variaciones Protegidas** | `IProveedorDivisas`, `IServicioPush` | Si cambia la API de divisas o el servicio push, solo cambia el adaptador |
| **Indirección / Fabricación Pura** | Repositories y Services | Clases de diseño que separan la lógica de la base de datos |

## GoF y otros
| Patrón | Dónde está |
|---|---|
| **Fábrica (Factory)** | `TransaccionFactory.crear()` decide si crea Ingreso, Egreso o Ahorro |
| **Adaptador (Adapter)** | `TrmApiAdapter` (API de divisas) y `FcmAdapter` (push) |
| **Repositorio** | `TransaccionRepository`, `CuentaRepository`… (Spring Data MongoDB) |
| **Inyección de dependencias** | Spring entrega los Services y Repositories por constructor |
