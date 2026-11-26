# 📝 Historias de Usuario

**16 historias de usuario.** Cada una tiene **Como / Quiero / Para**, criterios de aceptación, prioridad y puntos, su **validación INVEST** y los **criterios de aceptación en Gherkin** (español). Están en los issues con la etiqueta *Historia de Usuario*.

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

## Ejemplo (HU-05)
```gherkin
# language: es
Característica: Presupuesto por categoría

  Escenario: Ver el porcentaje consumido
    Dado que este mes gasté 153.000 en "Comida"
    Cuando creo un presupuesto de 400.000 para "Comida"
    Entonces veo 38,3 % consumido

  Escenario: Alerta al 80 %
    Dado un presupuesto de 400.000 para "Comida"
    Cuando el gasto llega a 320.000
    Entonces la barra cambia a color dorado
    Y recibo una alerta del 80 %

  Escenario: Alerta al 100 %
    Cuando el gasto llega a 400.000
    Entonces la barra cambia a rojo
    Y se muestra la alerta "Completado"
```
