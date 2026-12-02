# Prueba Técnica Ciencia de Datos — Conecta +

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/javiergonzalezbiia-ctrl/Predicci-n--clientes-90-dias/blob/main/solucion.ipynb)

Solución para estimar la probabilidad de cancelación a 90 días (`churn_90d`) de los clientes activos de **Conecta +** al **31 de diciembre de 2025**, definir a quién contactar bajo los supuestos económicos del negocio y documentar los hallazgos principales para la gerencia.

## Estructura del repositorio

* `README.md`: descripción del proyecto, estructura y guía de ejecución en Google Colab.
* `Proyecto_conecta+.ipynb`: notebook principal autocontenido y ejecutable de principio a fin.
* `requirements.txt`: librerías adicionales a las instaladas por defecto en Google Colab.
* `predicciones.csv`: predicciones para los 1.549 clientes en `clientes_a_puntuar` con columnas `cliente_id`, `probabilidad` y `contactar` (`0` o `1`).
* `MEMO.md`: síntesis ejecutiva de una página sin tecnicismos para gerencia.
* `BITACORA_IA.md`: bitácora del uso de inteligencia artificial, criterios aplicados, correcciones y tiempo invertido.

> **Nota sobre los datos:** los archivos de datos (`datos_conecta.zip`, `conecta.db`, `tickets.jsonl` y `eventos.jsonl.gz`) no se suben al repositorio.

## Cómo ejecutar en Google Colab

1. Haz clic en el botón **Open in Colab** al inicio de este archivo (o sube `solucion.ipynb` directamente a Google Colab).
2. Coloca `datos_conecta.zip` en Google Drive o súbelo al entorno de Colab (`/content/`) y descomprímelo para dejar disponibles `conecta.db`, `tickets.jsonl` y `eventos.jsonl.gz`.
3. Ejecuta todas las celdas en orden (`Entorno de ejecución` -> `Ejecutar todas`) para reproducir el flujo de Business Intelligence, Machine Learning, gráficos y exportación de `predicciones.csv`.
