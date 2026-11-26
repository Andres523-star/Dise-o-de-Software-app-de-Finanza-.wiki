# 💰 Mis Finanzas

## 1. Información General

**Mis Finanzas** es una aplicación para gestionar las finanzas personales y de negocio: registrar ingresos, egresos y ahorros en varias cuentas, controlar presupuestos con alertas, ahorrar con metas y compartir las finanzas con la pareja o un socio.

### 🔗 Enlaces de la app
- **App web + API Java (Spring Boot) en AWS:** http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com
- **Documentación de la API (Swagger):** http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com/swagger-ui/index.html
- **Versión PWA (Firebase):** https://mis-finanzas-app-2d508.web.app

### ✨ ¿Qué hace?
- Registro de ingresos, egresos y ahorros en varias cuentas (Efectivo, Nequi, Nu).
- Presupuestos mensuales por categoría con alertas al 80 %, 90 % y 100 %.
- Metas de ahorro con abonos.
- Cobros recurrentes (suscripciones y salarios).
- Conversión de divisas con la TRM.
- Multi-tableros (personal / negocio) y colaboración.

### 🎯 ¿Para qué sirve?
Ayuda a saber en qué se va el dinero, controlar el gasto antes de excederse, ahorrar con metas claras y compartir las finanzas con la pareja o un socio.

### 🛠️ Tecnologías
| Parte | Tecnología |
|---|---|
| Frontend | HTML + CSS + JavaScript |
| Backend | **Java 17 + Spring Boot** (API REST) |
| Base de datos | **MongoDB** |
| Despliegue | **AWS Elastic Beanstalk** |
| Pruebas | JUnit 5, Postman, Swagger |

Materia: **Diseño de Software** · Ver también el issue [#22 Información General](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/22).

---

## 2. Diagramas

### 1. Vista de Contexto

![Diagrama-1-Vista-de-Contexto](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-1-Vista-de-Contexto.png?raw=true)

Cómo se relaciona **Mis Finanzas** (frontend web + API Java con Spring Boot, desplegada en AWS) con su entorno. En el centro está el sistema y alrededor los actores y sistemas externos; cada flecha indica qué dato va y cuál vuelve.

- ⬆️ **Usuario (Propietario / Colaborador):** envía transacciones, cuentas, categorías, presupuestos, metas e invitaciones; recibe balances, alertas (80 % / 90 % / 100 %) y conversión de divisas.
- ➡️ **API de Divisas (TRM – open.er-api.com):** la app consulta la tasa y recibe la TRM en vivo.
- ⬇️ **Servidor de Notificaciones (Firebase FCM):** alertas push de cobros recurrentes y presupuesto. En la API Java el envío queda registrado (simulado) en el log.

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-1-Vista-de-Contexto.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-1-Vista-de-Contexto.vpd) · [Issue #17](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/17)

### 2. Vista Funcional (Componentes)

![Diagrama-2-Vista-de-Casos-de-Uso](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-2-Vista-de-Casos-de-Uso.png?raw=true)

La **vista funcional por componentes** de la API Java, organizada en capas:

- **Cliente Web (index.html):** HTML + CSS + JavaScript; se comunica por HTTP / JSON.
- **Capa de Presentación (Controllers):** TransaccionController, PresupuestoController, CuentaController, CategoriaController, TableroController, MetaAhorroController, CobroRecurrenteController, NotificacionController, DivisasController, UsuarioController.
- **Capa de Negocio (Services):** cada servicio ofrece una interfaz (IGestorTransacciones, IGestorPresupuestos, INotificador…). GestorTransacciones verifica el umbral con GestorPresupuestos y este avisa al Notificador (80/90/100 %).
- **Capa de Datos (Repositories):** repositorios Spring Data que persisten en **MongoDB**.
- **Adaptadores externos:** TrmApiAdapter (IProveedorDivisas → API de Divisas) y FcmAdapter (IServicioPush → Firebase FCM).

Cada capa depende solo de interfaces de la capa siguiente (**bajo acoplamiento**).

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-2-Vista-de-Casos-de-Uso.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-2-Vista-de-Casos-de-Uso.vpd) · [Issue #18](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/18)

### 3. Vista Lógica (Clases)

![Diagrama-3-Vista-Logica](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-3-Vista-Logica.png?raw=true)

Las **clases del dominio** implementadas en `misfinanzas-api/src/main/java/com/misfinanzas/model/`:

- **Usuario** y **Tablero** (con **Membresia** y su rol). El tablero agrupa cuentas, categorías, presupuestos, metas, cobros recurrentes, transacciones y notificaciones (composición ◆).
- **Transaccion** (abstracta) con `aplicar()` y `revertir()`, y sus subclases **Ingreso**, **Egreso** y **Ahorro** (**polimorfismo**).
- **TransaccionFactory** crea el tipo correcto (**patrón Fábrica**) y **CobroRecurrente** genera su propia transacción (**Creador**).
- **Cuenta** (`actualizarSaldo`, `verificarFondos` → **Experto en Información**), **Presupuesto** (alertas 80/90/100 %), **MetaAhorro** con sus **Abonos**, **Categoria** y **Notificacion**.
- Enumeraciones: TipoCuenta, TipoTablero, RolTablero, Frecuencia, TipoTransaccion y TipoNotificacion.

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-3-Vista-Logica.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-3-Vista-Logica.vpd) · [Issue #19](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/19)

### 4. Vista de Desarrollo

![Diagrama-4-Vista-de-Desarrollo](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-4-Vista-de-Desarrollo.png?raw=true)

Cómo está **organizado el código** de la API Java (`misfinanzas-api/`, Java 17 + Spring Boot + Maven):

- **MisFinanzasApplication.java:** arranca la aplicación.
- **resources/static/index.html:** frontend (botones, formulario, `fetch` a `/api`).
- **controller/ → service/ → repository/ → model/:** las capas del diseño.
- **dto/:** datos de entrada/salida con validaciones (`@Valid`, `@Positive`).
- **adapter/:** TrmApiAdapter y FcmAdapter. **exception/:** manejo de errores (400, 404, 422). **config/:** datos de demo y puerto 5000.
- **test/:** pruebas JUnit 5.
- Externos: MongoDB (Spring Data), open.er-api.com y Firebase Cloud Messaging.

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-4-Vista-de-Desarrollo.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-4-Vista-de-Desarrollo.vpd) · [Issue #20](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/20)

### 5. Vista de Despliegue

![Diagrama-5-Vista-de-Despliegue](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-5-Vista-de-Despliegue.png?raw=true)

**Dónde corre cada parte** del sistema:

- **Dispositivo del usuario → Navegador:** carga `index.html` (HTML + CSS + JS) y se conecta por **HTTP : 80 (REST / JSON)**.
- **AWS Elastic Beanstalk (us-east-2) → EC2 t3.small, Amazon Linux 2023, Corretto 17:** nginx (proxy :80) → **misfinanzas-api-1.0.0.jar** (Spring Boot, puerto 5000) → **MongoDB embebido**.
- **API de Divisas (TRM):** la API la consulta por **HTTPS**.
- **GitHub Actions:** compila el `.jar` que se sube a Elastic Beanstalk.

🔗 App en vivo: http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com

📎 [Imagen (.png)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-5-Vista-de-Despliegue.png) · [Archivo Visual Paradigm (.vpd)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-5-Vista-de-Despliegue.vpd) · [Issue #21](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/21)

---

## 3. Historias de Usuario

| ID | Historia | Issue |
|---|---|---|
| HU-01 | Registro e Inicio de Sesión Seguro | [#1](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/1) |
| HU-02 | Onboarding y Test de Personalidad Financiera | [#2](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/2) |
| HU-03 | Gestión del Tablero Principal y Multi-cuentas | [#3](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/3) |
| HU-04 | Registro de Transacciones Detalladas | [#4](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/4) |
| HU-05 | Configuración de Presupuestos y Alertas Visuales | [#5](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/5) |
| HU-06 | Metas de Ahorro (Booking y Futuro) | [#6](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/6) |
| HU-07 | Cobros Recurrentes y Suscripciones | [#7](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/7) |
| HU-08 | Analista Financiero (Compra/Venta de Divisas) | [#8](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/8) |
| HU-09 | Colaboración en Multi-tableros | [#9](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/9) |
| HU-10 | Experiencia PWA y Modo Offline | [#10](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/10) |
| HU-11 | Edición y Eliminación de Transacciones | [#11](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/11) |
| HU-12 | Personalización de Categorías | [#12](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/12) |
| HU-13 | Configuración Multimoneda | [#13](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/13) |
| HU-14 | Centro de Notificaciones y Alertas | [#14](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/14) |
| HU-15 | Exportar e Importar mis Datos | [#15](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/15) |
| HU-16 | Cambio de Idioma | [#16](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/issues/16) |

Versión con validación **INVEST** y criterios en **Gherkin**: [Historias de Usuario (INVEST + Gherkin)](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/wiki/Historias-de-Usuario) · archivos en [`docs/historias/`](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/tree/main/docs/historias).
