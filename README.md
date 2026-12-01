# 📉 Predicción de Churn y Estrategia de Retención — Conecta+

Solución a la prueba técnica de Ciencia de Datos para **Conecta+**, enfocada en identificar clientes en riesgo de cancelación a 90 días (corte al **31 de diciembre de 2025**), maximizar el retorno financiero de las campañas de retención y descubrir las causas raíz detrás del abandono.

---

## 🎯 Objetivos del Proyecto

1. **Predicción de Riesgo (Churn 90d):** Estimar la probabilidad de cancelación para cada cliente activo en `clientes_a_puntuar`.
2. **Optimización de Retención:** Definir a quién contactar maximizando el valor esperado bajo las restricciones presupuestales y tasas de éxito del negocio.
3. **Diagnóstico y Hallazgos:** Extraer *insights* accionables combinando datos transaccionales (SQLite) con datos no estructurados (tickets de soporte y logs de eventos).

---

## 📂 Estructura del Repositorio

```text
├── data/                    # (Opcional/Ignorado si pesa mucho) Datos crudos: conecta.db, tickets.jsonl, eventos.jsonl.gz
├── notebooks/               # Notebooks de exploración, limpieza, modelado y evaluación
│   └── solucion_conecta.ipynb
├── src/                     # Scripts modulares de procesamiento y modelado (si aplica)
├── predicciones.csv         # [OBLIGATORIO] Predicciones y decisión de contacto para clientes activos
├── BITACORA_IA.md           # [OBLIGATORIO] Registro de criterio y uso de herramientas de IA
├── requirements.txt         # Dependencias para ejecución gratuita en Google Colab / local
└── README.md                # Documentación principal del proyecto
```

---

## 💰 Supuestos de Negocio y Regla de Decisión

Para determinar la columna `contactar` en `predicciones.csv`, se evaluó el **Valor Esperado (EV)** de contactar a cada cliente frente a los parámetros financieros definidos:

| Parámetro | Valor |
| :--- | :--- |
| **Costo por contacto** | $25.000 COP |
| **Tasa de efectividad (retención)** | 40% |
| **Valor de cliente retenido** | 12 meses de su mensualidad actual |
| **Planes vigentes** | Básico ($23.900) · Estándar ($34.900) · Premium ($49.900) · Familiar ($59.900) |

> **Criterio de contacto:** Se recomienda contactar (`contactar = 1`) únicamente cuando el beneficio esperado supera el costo de la llamada:  
> $P(\text{churn}) \times 0.40 \times (12 \times \text{Mensualidad}) > \$25.000\text{ COP}$

---

## 🛠️ Metodología y Resumen de Resultados

* **Integración y Limpieza:** Cruce relacional de `conecta.db` (`clientes`, `suscripciones`, `facturas`) con señales extraídas de `tickets.jsonl` (sentimiento/categorías) y `eventos.jsonl.gz` (frecuencia de uso y errores en app), evitando *data leakage* respecto a las fechas de corte.
* **Modelado:** *[Ej. Se entrenaron modelos LightGBM / Regresión Logística validados con corte temporal. El modelo seleccionado alcanzó un ROC-AUC de X.XX y PR-AUC de X.XX]*.
* **Impacto Estimado:** *[Ej. Se sugiere contactar a X clientes, proyectando un ahorro neto de $XX.XXX.XXX COP]*.
* **Hallazgo Principal:** *[Resume aquí en 1-2 líneas tu hallazgo abierto más importante para la gerencia]*.

---

## 🚀 Cómo Ejecutar el Proyecto

El flujo completo está diseñado para correr sin costos en **Google Colab** o en un entorno local con Python 3.10+:

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com
   cd tu-repositorio
   ```
2. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Ejecutar el pipeline:**
   * Abre `notebooks/Conecta_Machine_Learning.ipynb` en Google Colab.
   * Asegúrate de tener `Bases de datos Proyecto` en tu entorno o Google Drive.
   * Ejecuta todas las celdas en orden para reproducir el análisis y regenerar `predicciones.csv`.

---

## 📋 Declaración de Entrega

* **Nivel aplicado:** *[Junior / Semi Senior / Senior]*
* **Tiempo total invertido:** *[Ej. 7.5 horas]*
* **Uso de IA:** Documentado con detalle en [`BITACORA_IA.md`](./BITACORA_IA.md).
* **Bonus incluido:** *[Ej. Dashboard en Streamlit / Ninguno]*
