# ▶️ Cómo ejecutar y probar

## Correr en local
1. Requisito: **Java 17**.
2. Abrir la carpeta `misfinanzas-api` en IntelliJ IDEA o VS Code.
3. Ejecutar `MisFinanzasApplication.java` (o `mvn spring-boot:run`).
4. Abrir http://localhost:8080 → frontend · http://localhost:8080/swagger-ui.html → Swagger.

Al iniciar se cargan datos de ejemplo: tablero `tablero-demo`, cuentas `cta-nu`, `cta-nequi`, `cta-efectivo`, categorías `cat-comida`, `cat-salario`…

## Pruebas
- **JUnit 5:** `mvn test` – 19 pruebas (polimorfismo de transacciones, alertas de presupuesto, metas y cobros).
- **Postman:** importar `misfinanzas-api/postman/MisFinanzas-API-Java.postman_collection.json` (38 peticiones).
- **Swagger:** probar cada endpoint desde el navegador.
- **GitHub Actions:** cada push compila y ejecuta las pruebas automáticamente.
