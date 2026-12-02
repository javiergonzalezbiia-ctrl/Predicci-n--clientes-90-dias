# Bitácora de Uso de Inteligencia Artificial — Prueba Técnica Ciencia de Datos (Conecta +)

## Tiempo invertido aproximado
* **Tiempo total estimado:** ~6 a 8 horas (incluyendo exploración, limpieza e integración de fuentes, modelado y validación temporal, cálculo de decisión económica, redacción de entregables y preparación de defensa).

## Momentos clave de uso de IA

### 1. Inspección de esquemas y detección de problemas en los datos
* **Qué pedí:** revisar las estructuras de las tablas relacionales y de los archivos de eventos y tickets para construir un diccionario de datos y detectar anomalías.
* **Qué acepté:** la identificación de inconsistencias de formato en `ciudad` (como variantes de Bogotá, Medellín, Cali y Barranquilla) y la necesidad de limpiar prefijos en códigos de cliente (`CL-`) antes de cruzar.
* **Qué rechacé o corregí:** ajusté la lectura de `tickets` al comprobar en el dataset completo que existe un cambio de esquema sin solapamiento el 1 de junio de 2025 (pasando de columnas planas en inglés a estructuras JSON en español con zona horaria `-05:00` y mensajes en lista); también verifiqué que `CRASH_ON_START` se concentra fuertemente en Android `5.2.0` (`10.953` eventos).

### 2. Construcción de variables sin fuga temporal y validación del modelo
* **Qué pedí:** estructurar el pipeline en Google Colab siguiendo el flujo Business Intelligence -> Machine Learning -> Resultados Gráficos para predecir `churn_90d`.
* **Qué acepté:** el uso de validación temporal entrenando en cortes anteriores (`2025-03-31` y `2025-06-30`) y evaluando en un corte posterior (`2025-09-30`), junto con métricas como ROC-AUC, PR-AUC y Log-Loss.
* **Qué rechacé o corregí:** corregí el filtro de pagos tardíos en `facturas` para evitar desalineaciones de índice y aseguré que toda agregación respete estrictamente `fecha <= fecha_corte` (y `<= 2025-12-31` para `clientes_a_puntuar`).

### 3. Regla de decisión económica y comunicación ejecutiva
* **Qué pedí:** traducir las probabilidades estimadas a la decisión binaria `contactar` (`0` o `1`) para `predicciones.csv` y redactar una síntesis gerencial.
* **Qué acepté:** calcular el valor esperado individual (`probabilidad * 0.40 * (12 * mensualidad_plan) - 25000`) y filtrar `valor_esperado > 0` en lugar de usar un umbral fijo arbitrario de probabilidad.
* **Qué rechacé o corregí:** verifiqué que cada plan utilice su mensualidad vigente (`23.900`, `34.900`, `49.900` y `59.900 COP`) y depuré `MEMO.md` para eliminar tecnicismos y dejar explícitos los supuestos y limitaciones de negocio.
