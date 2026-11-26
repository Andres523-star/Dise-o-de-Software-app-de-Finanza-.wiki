# 📐 Diagramas (modelo 4+1)

Los archivos editables (`.vpd`, Visual Paradigm) y las imágenes están en [`docs/diagramas/`](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/tree/main/docs/diagramas). Cada diagrama también tiene su issue con la etiqueta *Diagrama*.

---
## 1. Vista de Contexto

![Diagrama-1-Vista-de-Contexto](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-1-Vista-de-Contexto.png?raw=true)

Cómo se relaciona **Mis Finanzas** (frontend web + API Java con Spring Boot, desplegada en AWS) con su entorno. En el centro está el sistema y alrededor los actores y sistemas externos; cada flecha indica qué dato va y cuál vuelve.

- ⬆️ **Usuario (Propietario / Colaborador):** envía transacciones, cuentas, categorías, presupuestos, metas e invitaciones; recibe balances, alertas (80 % / 90 % / 100 %) y conversión de divisas.
- ➡️ **API de Divisas (TRM – open.er-api.com):** la app consulta la tasa y recibe la TRM en vivo.
- ⬇️ **Servidor de Notificaciones (Firebase FCM):** alertas push de cobros recurrentes y presupuesto. En la API Java el envío queda registrado (simulado) en el log.

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-1-Vista-de-Contexto.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-1-Vista-de-Contexto.vpd) · [Issue #17](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/17)

---
## 2. Vista Funcional (Componentes)

![Diagrama-2-Vista-de-Casos-de-Uso](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-2-Vista-de-Casos-de-Uso.png?raw=true)

La **vista funcional por componentes** de la API Java, organizada en capas:

- **Cliente Web (index.html):** HTML + CSS + JavaScript; se comunica por HTTP / JSON.
- **Capa de Presentación (Controllers):** TransaccionController, PresupuestoController, CuentaController, CategoriaController, TableroController, MetaAhorroController, CobroRecurrenteController, NotificacionController, DivisasController, UsuarioController.
- **Capa de Negocio (Services):** cada servicio ofrece una interfaz (IGestorTransacciones, IGestorPresupuestos, INotificador…). GestorTransacciones verifica el umbral con GestorPresupuestos y este avisa al Notificador (80/90/100 %).
- **Capa de Datos (Repositories):** repositorios Spring Data que persisten en **MongoDB**.
- **Adaptadores externos:** TrmApiAdapter (IProveedorDivisas → API de Divisas) y FcmAdapter (IServicioPush → Firebase FCM).

Cada capa depende solo de interfaces de la capa siguiente (**bajo acoplamiento**).

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-2-Vista-de-Casos-de-Uso.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-2-Vista-de-Casos-de-Uso.vpd) · [Issue #18](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/18)

---
## 3. Vista Lógica (Clases)

![Diagrama-3-Vista-Logica](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-3-Vista-Logica.png?raw=true)

Las **clases del dominio** implementadas en `misfinanzas-api/src/main/java/com/misfinanzas/model/`:

- **Usuario** y **Tablero** (con **Membresia** y su rol). El tablero agrupa cuentas, categorías, presupuestos, metas, cobros recurrentes, transacciones y notificaciones (composición ◆).
- **Transaccion** (abstracta) con `aplicar()` y `revertir()`, y sus subclases **Ingreso**, **Egreso** y **Ahorro** (**polimorfismo**).
- **TransaccionFactory** crea el tipo correcto (**patrón Fábrica**) y **CobroRecurrente** genera su propia transacción (**Creador**).
- **Cuenta** (`actualizarSaldo`, `verificarFondos` → **Experto en Información**), **Presupuesto** (alertas 80/90/100 %), **MetaAhorro** con sus **Abonos**, **Categoria** y **Notificacion**.
- Enumeraciones: TipoCuenta, TipoTablero, RolTablero, Frecuencia, TipoTransaccion y TipoNotificacion.

#### 🧩 Patrones GRASP en este diagrama
- **Experto en Información:** `Cuenta.verificarFondos()`, `Presupuesto.porcentajeConsumido()` y `Tablero.calcularBalance()`: calcula la clase que tiene los datos.
- **Creador:** `CobroRecurrente.generarTransaccion()` crea la transacción porque tiene sus datos; `MetaAhorro` crea sus `Abono`.
- **Polimorfismo:** `Transaccion.aplicar()` / `revertir()`: Ingreso suma, Egreso resta y Ahorro aparta, con la misma llamada.
- **Alta Cohesión:** cada clase tiene una sola responsabilidad (Cuenta = saldo, Presupuesto = límites y alertas, MetaAhorro = progreso del ahorro).
- **Fábrica (GoF):** `TransaccionFactory.crear()` decide qué subclase crear.

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-3-Vista-Logica.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-3-Vista-Logica.vpd) · [Issue #19](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/19)

---
## 4. Vista de Desarrollo

![Diagrama-4-Vista-de-Desarrollo](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-4-Vista-de-Desarrollo.png?raw=true)

Cómo está **organizado el código** de la API Java (`misfinanzas-api/`, Java 17 + Spring Boot + Maven):

- **MisFinanzasApplication.java:** arranca la aplicación.
- **resources/static/index.html:** frontend (botones, formulario, `fetch` a `/api`).
- **controller/ → service/ → repository/ → model/:** las capas del diseño.
- **dto/:** datos de entrada/salida con validaciones (`@Valid`, `@Positive`).
- **adapter/:** TrmApiAdapter y FcmAdapter. **exception/:** manejo de errores (400, 404, 422). **config/:** datos de demo y puerto 5000.
- **test/:** pruebas JUnit 5.
- Externos: MongoDB (Spring Data), open.er-api.com y Firebase Cloud Messaging.

#### 🧩 Patrones GRASP en este diagrama
- **Controlador:** el paquete `controller/` recibe las peticiones HTTP y delega en `service/`.
- **Bajo Acoplamiento:** `controller/` depende de interfaces de `service/` (IGestorTransacciones…), no de clases concretas.
- **Alta Cohesión:** cada paquete tiene un solo propósito (presentación, negocio, datos, modelo, errores).
- **Fabricación Pura / Indirección:** `repository/` separa la lógica de negocio de MongoDB.
- **Variaciones Protegidas:** `adapter/` (IProveedorDivisas, IServicioPush) aísla las APIs externas; si cambian, solo cambia el adaptador.

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-4-Vista-de-Desarrollo.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-4-Vista-de-Desarrollo.vpd) · [Issue #20](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/20)

---
## 5. Vista de Despliegue

![Diagrama-5-Vista-de-Despliegue](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-5-Vista-de-Despliegue.png?raw=true)

**Dónde corre cada parte** del sistema:

- **Dispositivo del usuario → Navegador:** carga `index.html` (HTML + CSS + JS) y se conecta por **HTTP : 80 (REST / JSON)**.
- **AWS Elastic Beanstalk (us-east-2) → EC2 t3.small, Amazon Linux 2023, Corretto 17:** nginx (proxy :80) → **misfinanzas-api-1.0.0.jar** (Spring Boot, puerto 5000) → **MongoDB embebido**.
- **API de Divisas (TRM):** la API la consulta por **HTTPS**.
- **GitHub Actions:** compila el `.jar` que se sube a Elastic Beanstalk.

🔗 App en vivo: http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-5-Vista-de-Despliegue.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-5-Vista-de-Despliegue.vpd) · [Issue #21](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/21)
