# used-car-price-prediction

## Descripción del Proyecto

Rusty Bargain es un servicio de venta de coches de segunda mano que está desarrollando una aplicación para estimar el valor de mercado de vehículos.

El objetivo de este proyecto es construir un modelo de Machine Learning capaz de predecir el precio de un coche a partir de sus características, historial y especificaciones técnicas.

---

## Objetivo

Desarrollar un modelo de regresión para predecir la variable:

- Price (precio en euros)

Evaluado mediante la métrica:

- RMSE (Root Mean Squared Error)

Además, se consideran tres factores clave:

- Calidad de la predicción
- Velocidad de predicción
- Tiempo de entrenamiento

---

## Dataset

El conjunto de datos incluye información detallada de vehículos:

- DateCrawled: fecha de extracción del perfil
- VehicleType: tipo de carrocería
- RegistrationYear: año de matriculación
- Gearbox: tipo de transmisión
- Power: potencia (CV)
- Model: modelo del vehículo
- Mileage: kilometraje
- RegistrationMonth: mes de matriculación
- FuelType: tipo de combustible
- Brand: marca
- NotRepaired: estado de reparación
- DateCreated: fecha de creación del perfil
- NumberOfPictures: número de imágenes
- PostalCode: código postal
- LastSeen: última actividad del usuario

Variable objetivo:

- Price

---

## Metodología

### 1. Análisis Exploratorio de Datos

- Distribución del precio
- Identificación de valores atípicos
- Análisis de variables categóricas y numéricas

### 2. Preprocesamiento

- Manejo de valores nulos
- Codificación de variables categóricas
- Escalado de variables (para modelos lineales)

### 3. Modelos Evaluados

Modelos lineales:

- Linear Regression
- Ridge

Modelos basados en árboles:

- Random Forest
- Gradient Boosting
- XGBoost
- LightGBM
- CatBoost

---

## Resultados

### Modelos lineales (con escalado)

- Linear Regression: RMSE ≈ 2779
- Ridge: RMSE ≈ 2779

### Modelos basados en árboles

- Random Forest: RMSE ≈ 1700
- Gradient Boosting: RMSE ≈ 1596
- XGBoost: RMSE ≈ 1553
- LightGBM: RMSE ≈ 1707
- CatBoost: RMSE ≈ 1692

---

## Análisis de Resultados

### Comparación general

- Los modelos lineales presentan un rendimiento significativamente inferior
- Los modelos de boosting capturan mejor la complejidad del problema
- XGBoost logra el mejor desempeño global

---

### Mejor modelo: XGBoost

Configuración óptima:

- max_depth = 17
- n_estimators = 110

Rendimiento:

- RMSE validación ≈ 1552
- RMSE test ≈ 1550–1600

Ventajas:

- Mayor precisión
- Buena generalización
- Predicción rápida una vez entrenado

---

## Tiempo de Entrenamiento

El tiempo elevado de entrenamiento se debe a:

- Búsqueda de hiperparámetros:
  - Evaluación de múltiples combinaciones
- Tamaño del dataset:
  - Más de 340,000 registros
- Complejidad de los modelos:
  - XGBoost y CatBoost son computacionalmente intensivos

Comparación:

- XGBoost: tiempo moderado
- CatBoost: ~5 minutos
- LightGBM: ~1 minuto 42 segundos

---

## Conclusiones

- El objetivo del proyecto fue cumplido con éxito
- XGBoost es el mejor modelo en términos de precisión
- Existe un trade-off entre rendimiento y tiempo de entrenamiento
- Los modelos de boosting son más adecuados para datos complejos como precios de autos usados

---
