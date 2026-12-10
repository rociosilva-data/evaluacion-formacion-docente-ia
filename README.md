# Evaluación comparativa de un trayecto de formación docente en IA

**Rocío Silva · Trabajo Final Integrador · Diplomatura en Análisis de Datos y Políticas Públicas (UBA)**

Caso de portfolio basado en el trabajo académico de 2026, adaptado con tres encuestas íntegramente sintéticas. Conserva el procedimiento de análisis del notebook original y las diferencias entre estructuras de exportación. No contiene resultados institucionales, textos originales ni registros reales.

## Pregunta de evaluación
¿Cómo comparar las valoraciones de una propuesta virtual de formación docente entre cohortes e identificar intereses y oportunidades de mejora?

## Metodología
- Ingesta de Excel con estructuras heterogéneas, homologación de categorías y validación de identificadores.
- Modelo relacional SQLite con claves primarias y foráneas y tablas de relación para preguntas de respuesta múltiple.
- Distribuciones Likert de siete dimensiones; comparación por cohorte, nivel y rol.
- Análisis de selecciones múltiples sobre el total de menciones de cada cohorte, y análisis exploratorio de respuestas abiertas por reglas.
- Comparación de intereses antes y después de incorporar nuevas menciones de textos abiertos.

## Visualizaciones
![Modelo relacional](resultados_IA_en_la_escuela/diagrama_entidad_relacion.png)
![Valoración de contenidos](resultados_IA_en_la_escuela/grafico_valoracion_contenidos.png)
![Intereses](resultados_IA_en_la_escuela/grafico_tematica.png)

## Reproducir
Desde la raíz del repositorio:
```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```
Abrir `notebooks/TFI_IA_en_la_escuela.ipynb` y ejecutar todas las celdas. Se generan CSV, una base SQLite y gráficos en `resultados_IA_en_la_escuela/`.

## Límites
Las métricas son descriptivas. La encuesta de cierre puede presentar sesgo de selección. Las categorías abiertas son preliminares y requieren validación humana. Los resultados de esta demostración no representan una evaluación institucional real. La distribución de menciones se calcula sobre selecciones totales (criterio explicitado en el informe académico); la comparación antes/después utiliza encuestas con al menos una selección cerrada.
