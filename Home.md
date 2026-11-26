# 💰 Mis Finanzas – Wiki

App de **finanzas personales y compartidas** para la materia **Diseño de Software** (Universidad Cooperativa de Colombia).
Permite registrar ingresos, gastos y ahorros en varias cuentas, controlar presupuestos con alertas, crear metas de ahorro, manejar cobros recurrentes y convertir divisas (TRM).

## 🚀 App en vivo
- **App web (frontend + API Java):** http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com
- **Documentación interactiva (Swagger):** http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com/swagger-ui/index.html

## 🧱 Tecnologías
| Parte | Tecnología |
|---|---|
| Frontend | HTML + CSS + JavaScript (`index.html`) |
| Backend | **Java 17 + Spring Boot 3.5** (API REST) |
| Base de datos | **MongoDB** (Spring Data MongoDB) |
| Despliegue | **AWS Elastic Beanstalk** (EC2, Amazon Linux 2023, Corretto 17) |
| Integración continua | GitHub Actions (compila, ejecuta pruebas y genera el `.jar`) |
| Pruebas | JUnit 5, Postman, Swagger |

## 📚 Contenido
1. [[Arquitectura]] – capas y flujo de una petición
2. [[Diagramas]] – las 5 vistas (contexto, componentes, lógica, desarrollo, despliegue)
3. [[Historias de Usuario]] – 21 historias INVEST + Gherkin
4. [[Patrones de Diseño]] – GRASP y GoF aplicados en el código
5. [[API REST]] – endpoints y ejemplos
6. [[Despliegue en AWS]] – cómo está publicada la app
7. [[Cómo ejecutar y probar]] – correr local, Postman y JUnit

## 📁 Estructura del repositorio
```
misfinanzas-api/        → API Java (Spring Boot) + frontend web (static/index.html)
docs/historias/         → historias de usuario (un .md por historia)
docs/diagramas/         → diagramas .vpd (Visual Paradigm) y .png
docs/trazabilidad.md    → historia → clase → código → endpoint → prueba
.github/workflows/      → GitHub Actions
frontend/, functions/   → versión PWA anterior (Firebase)
```
