# 📐 Diagramas (modelo 4+1)

Los archivos editables (`.vpd`, Visual Paradigm) y las imágenes están en [`docs/diagramas/`](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/tree/main/docs/diagramas).

## 1. Vista de Contexto
Actores y sistemas externos: Usuario, API de Divisas (TRM) y Firebase Cloud Messaging.
![Diagrama 1](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-1-Vista-de-Contexto.png?raw=true)

## 2. Vista Funcional / Componentes
Capas Controller → Service → Repository → MongoDB, con interfaces ofrecidas/requeridas y adaptadores externos.
![Diagrama 2](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-2-Vista-de-Casos-de-Uso.png?raw=true)

## 3. Vista Lógica (clases)
Clases del dominio: Tablero, Cuenta, Categoria, Transaccion (Ingreso/Egreso/Ahorro), Presupuesto, MetaAhorro, CobroRecurrente…
![Diagrama 3](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-3-Vista-Logica.png?raw=true)

## 4. Vista de Desarrollo
Organización del código en paquetes.
![Diagrama 4](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-4-Vista-de-Desarrollo.png?raw=true)

## 5. Vista de Despliegue
Dónde corre cada parte (navegador del usuario, AWS Elastic Beanstalk, MongoDB, servicios externos).
![Diagrama 5](https://github.com/Andres523-star/Dise-o-de-Software-app-de-Finanza-/blob/main/docs/diagramas/Diagrama-5-Vista-de-Despliegue.png?raw=true)

## Relación diagrama ↔ código
| Diagrama | Dónde se ve en el código |
|---|---|
| 2 – Componentes | `controller/`, `service/`, `repository/`, `adapter/` |
| 3 – Lógica | `model/` (mismas clases, atributos y métodos) |
| 4 – Desarrollo | estructura de carpetas de `misfinanzas-api/` |
| 5 – Despliegue | `application.properties` (puerto 5000) y AWS Elastic Beanstalk |
