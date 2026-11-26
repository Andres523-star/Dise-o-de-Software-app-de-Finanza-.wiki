# ☁️ Despliegue en AWS

La app está publicada en **AWS Elastic Beanstalk** (región us-east-2, Ohio):
👉 http://misfinanzas-api-andres.us-east-2.elasticbeanstalk.com

| Elemento | Valor |
|---|---|
| Servicio | AWS Elastic Beanstalk (un solo servidor) |
| Servidor | EC2 **t3.small** · Amazon Linux 2023 · **Corretto 17** (Java) |
| Proxy | nginx en el puerto 80 → la app en el puerto **5000** (`server.port=${PORT}`) |
| Artefacto | `misfinanzas-api-1.0.0.jar` (Spring Boot, incluye el `index.html`) |
| Base de datos | MongoDB embebido en el mismo servidor (perfil `embebido`); perfil `mongo` para un MongoDB externo con `MONGODB_URI` |

## Cómo se publica una nueva versión
1. Se hace **push** a `main`.
2. **GitHub Actions** (`.github/workflows/misfinanzas-api.yml`) compila con Maven, ejecuta las pruebas JUnit y genera el `.jar` como artefacto.
3. En Elastic Beanstalk: **Upload and deploy** → se sube el `.jar` → **Deploy**.
4. Cuando la salud queda en **Ok**, la nueva versión está en línea.
