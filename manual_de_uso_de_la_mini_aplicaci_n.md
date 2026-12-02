# Manual de Uso: Mini Aplicación de Consulta y Simulación de Retención

Esta guía explica cómo operar la **mini aplicación interactiva** integrada en el notebook de **Conecta +**, qué cálculos realiza por debajo y qué limitaciones debes tener presentes al presentarla a usuarios de negocio o en la sustentación técnica.

---

## 1. ¿Para qué sirve esta herramienta?

La mini aplicación permite a un **analista comercial o agente de retención** consultar de forma individual a cualquiera de los **1.549 clientes activos al 31 de diciembre de 2025** (`clientes_a_puntuar`), entender por qué el modelo le asigna cierto nivel de riesgo y simular en tiempo real cómo cambia la decisión de contacto si se modifican los presupuestos o la efectividad de la oferta.

---

## 2. Controles de la interfaz (`ipywidgets`)

Al ejecutar la celda de la mini aplicación en Google Colab, aparecerán tres controles interactivos en la parte superior:

1. **`Cliente ID` (Menú desplegable):** Permite seleccionar el identificador numérico de cualquier cliente activo en el padrón a puntuar (ordenados de menor a mayor, por ejemplo `10007`).
2. **`Costo COP` (Deslizador numérico):** Ajusta el costo operativo de realizar una llamada u ofrecer el beneficio de retención.
   * *Valor por defecto:* **`25.000 COP`** (supuesto base del negocio).
   * *Rango de simulación:* `10.000 COP` a `50.000 COP` (en saltos de `2.500 COP`).
3. **`% Retención` (Deslizador decimal):** Ajusta la probabilidad estimada de que el cliente acepte la oferta y desista de cancelar.
   * *Valor por defecto:* **`0.40`** (`40%`, supuesto base del negocio).
   * *Rango de simulación:* `0.10` (`10%`) a `0.70` (`70%`) en pasos de `0.05`.

---

## 3. Interpretación de la ficha de resultados

Cada vez que mueves un deslizador o cambias de cliente, la pantalla se actualiza automáticamente mostrando 5 líneas de información:

* **Perfil demográfico y contractual:** Muestra el `Segmento` (`Personal` o `Pyme`), la `Ciudad` normalizada, el `Plan vigente` con su tarifa mensual oficial y la `Antigüedad` en días al 31 de diciembre de 2025.
* **Probabilidad estimada de fuga (90d):** Es la predicción calculada en tiempo real por el modelo `HistGradientBoosting` sobre las variables históricas del cliente.
* **Valor esperado de retención (COP):** Resultado de aplicar la ecuación financiera:
  $$\text{Valor Esperado} = (\text{Probabilidad de Fuga} \times \text{\% Retención} \times 12 \times \text{Mensualidad}) - \text{Costo de Contacto}$$
* **Decisión (`CONTACTAR (1)` vs. `NO CONTACTAR (0)`):**
  * Si el **Valor Esperado > 0 COP**, la decisión es **`CONTACTAR (1)`** (el ingreso esperado a 12 meses supera el costo de la gestión).
  * Si el **Valor Esperado ≤ 0 COP**, la decisión es **`NO CONTACTAR (0)`** (contactarlo generaría pérdida esperada).
* **Factores clave observados:** Traduce las variables técnicas del cliente a alertas de negocio comprensibles:
  * *Fallos críticos en la app:* Cantidad de eventos `CRASH_ON_START` en los últimos 90 días.
  * *Comportamiento de pago:* Porcentaje de facturas pagadas fuera de fecha (`tasa_mora`).
  * *Fricción en soporte:* Cantidad de tickets abiertos o relacionados con cancelación en los últimos 90 días.
  * *Nivel de uso:* Alerta de baja actividad si tuvo `2` o menos eventos en los últimos 30 días.

---

## 4. Limitaciones y casos borde (para defender en vivo)

Si te preguntan **"¿dónde puede fallar esta mini aplicación?"**, ten presentes estos tres puntos técnicos:

1. **Explicabilidad heurística vs. exacta:** Las señales mostradas en pantalla se basan en reglas de negocio sobre las variables más críticas (`crash_90`, `tasa_mora`, `tk_cancel_90`, `ev_30`). No corresponden a valores exactos de contribución matemática por árbol (como *SHAP values*), por lo que un cliente sin estas 4 alertas puede tener riesgo alto debido a otras combinaciones (como su plan o antigüedad).
2. **Universo cerrado de clientes y planes:** La consulta busca exclusivamente dentro de los 1.549 clientes precargados en `df_score_feat`. Si ingresara un plan nuevo no contemplado en el diccionario `PRECIOS_PLAN`, el sistema le asignaría por defecto la tarifa del plan Básico (`23.900 COP`).
3. **Dependencia del entorno interactivo:** Los deslizadores de `ipywidgets` requieren un *kernel* activo de Python (como Google Colab o Jupyter Notebook) para recalcular dinámicamente; en visores estáticos (como la vista previa de GitHub) solo se mostrará la última salida guardada.