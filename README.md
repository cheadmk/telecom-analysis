# 📊 ConnectaTel – Análisis de Comportamiento de Clientes (2024)

## 🧭 Objetivo del proyecto
Este proyecto tiene como objetivo analizar el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, para identificar patrones de uso en llamadas y mensajes, detectar valores atípicos y construir segmentaciones de clientes que permitan optimizar la oferta de planes y mejorar la experiencia del usuario.

---
## 📁 Datasets utilizados

Se trabajó con tres fuentes de datos:
- **plans.csv**  
  Información de los planes disponibles: precios, minutos incluidos, GB incluidos y costos por excedentes.
- **users_latam.csv**  
  Información de los clientes: edad, ciudad, fecha de registro, plan contratado y estado de churn.
- **usage.csv**  
  Registro de actividad de los usuarios: llamadas (duración) y mensajes (longitud).

---

## 🔄 Etapas del análisis
El proyecto se desarrolló en las siguientes fases:

### 1. Carga y exploración de datos
- Importación de datasets.
- Revisión de estructura, tipos de datos y valores faltantes.

### 2. Limpieza de datos
- Reemplazo de valores sentinels (ej. `"?"` en ciudad).
- Imputación de valores atípicos (ej. edad).
- Corrección de fechas fuera de rango (posteriores a 2024).
- Manejo de valores nulos según su contexto (MAR).

### 3. Análisis descriptivo
- Estadísticas descriptivas de variables numéricas.
- Distribución de planes y variables categóricas.

### 4. Agregación de datos
- Cálculo de métricas por usuario:
  - Cantidad de mensajes.
  - Cantidad de llamadas.
  - Total de minutos de llamadas.
- Unión con datos demográficos de usuarios.

### 5. Visualización
- Histogramas de edad y consumo.
- Análisis de distribuciones por plan.
- Identificación de sesgos y patrones de consumo.

### 6. Detección de outliers
- Uso de boxplots.
- Cálculo de límites mediante el método IQR.
- Evaluación del impacto de valores extremos.

### 7. Segmentación de clientes
- Segmentación por uso: Bajo, Medio y Alto.
- Segmentación por edad: Joven, Adulto y Adulto Mayor.

### 8. Insight ejecutivo
- Identificación de problemas de calidad de datos.
- Análisis de segmentos más valiosos.
- Recomendaciones estratégicas para negocio.

---
## 📊 Principales hallazgos

- Existen usuarios con patrones de consumo significativamente superiores al promedio.
- Los datos presentan inconsistencias menores (fechas fuera de rango y valores sentinels).
- La base de clientes está concentrada principalmente en usuarios adultos y de uso medio.
- Los segmentos de alto consumo representan una oportunidad clave para optimización de planes.

---
## 🚀 Cómo ejecutar el proyecto

### Opción 1: Google Colab (recomendado)
1. Abre Google Colab: https://colab.research.google.com/
2. Sube el notebook `.ipynb`.
3. Ejecuta las celdas en orden.

### Opción 2: Jupyter Notebook local
1. Instala dependencias:
   ```bash
   pip install pandas numpy matplotlib seaborn
   
2. Abre Jupyter Notebook:
jupyter notebook

3. Ejecuta el archivo .ipynb.

📌 Reproducibilidad

Para reproducir el análisis:
Mantener los datasets originales en la carpeta /datasets/.
Ejecutar las celdas en orden secuencial.
No modificar las reglas de limpieza para mantener consistencia en los resultados.

👤 Autor: Carlos Humberto Cabeza Galvis

Proyecto desarrollado como parte de formación en análisis de datos:
Python (pandas, numpy)
Visualización (matplotlib, seaborn)
Análisis exploratorio de datos (EDA)
Segmentación de clientes
