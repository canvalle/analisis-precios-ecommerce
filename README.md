# Análisis Exploratorio de Precios, Descuentos y Calificaciones en E-Commerce

En el comercio electrónico, las rebajas agresivas suelen presentarse como el principal motor de conversión y satisfacción del cliente. Sin embargo, cuando se analiza un catálogo completo desde los datos, surgen preguntas clave para cualquier estrategia comercial: **¿son reales los porcentajes de descuento publicados?, ¿qué categorías sostienen el volumen de oferta y cuáles lideran las promociones?, ¿existe algún vínculo real entre el tamaño del descuento y la calificación que otorgan los compradores?**

Este proyecto aborda estas preguntas mediante un Análisis Exploratorio de Datos (EDA) sobre un catálogo de **1.465 publicaciones de e-commerce**, aplicando técnicas de limpieza, auditoría matemática de precios, estadística descriptiva y visualización en Python.

---

## El Problema de Negocio y Objetivos

El objetivo del análisis fue transformar un registro crudo de productos y reseñas en un diagnóstico comercial accionable, estructurado en cuatro ejes:

1. **Integridad de precios:** Verificar si los descuentos anunciados coinciden con la diferencia matemática entre el precio de lista y el precio final.
2. **Estructura del catálogo:** Identificar qué categorías concentran la oferta y dónde se aplican las políticas promocionales más agresivas.
3. **Comportamiento de precios y dispersión:** Evaluar la asimetría de los valores y detectar valores atípicos (*outliers*) que distorsionan los promedios tradicionales.
4. **Impacto en el cliente:** Determinar si los descuentos más altos impulsan mejores calificaciones (*rating*) o un mayor volumen de reseñas.

---

## Limpieza y Preparación de Datos

El dataset original presentaba las 16 columnas almacenadas como cadenas de texto (`str`), con símbolos de moneda, separadores de miles, caracteres anómalos y registros duplicados. El flujo de preparación en `notebooks/01_eda_precios.ipynb` incluyó:

* **Deduplicación:** Se identificaron y eliminaron 114 filas con `product_id` repetido, conservando **1.351 productos únicos**.
* **Normalización de tipos:** Se eliminaron símbolos de moneda (`₹`), signos de porcentaje (`%`) y comas de miles en precios y conteos de reseñas para convertirlos a formatos numéricos (`float`).
* **Tratamiento de anomalías y nulos:** Se detectó un carácter inválido (`|`) infiltrado en la columna `rating` y 2 valores faltantes en `rating_count`. Al representar apenas el 0,22% del catálogo, esos 3 registros fueron descartados, consolidando una muestra final de **1.348 productos completos**.
* **Feature Engineering y jerarquía de categorías:** Se extrajo la categoría principal de cada ruta jerárquica (`main_category`) y se crearon variables de control (`actual_savings`, `discount_calculated` y `discount_dif`) para auditar la veracidad de las ofertas.

---

## Hallazgos Clave

### 1. Transparencia en los descuentos y fuerte asimetría de precios
La auditoría matemática confirmó que **0 productos** presentan discrepancias superiores al 1% entre el porcentaje de descuento publicado y el cálculo real sobre el precio de lista. 

Por otro lado, la distribución de precios muestra una marcada asimetría hacia la derecha: mientras el precio final promedio es de **3.310**, la mediana se ubica en **899** (con máximos que alcanzan los **77.990**). Un patrón similar ocurre en la cantidad de reseñas (`rating_count`), donde la media (**17.657**) casi cuadruplica a la mediana (**4.740**), evidenciando que un grupo reducido de productos estrella concentra gran parte de la tracción del catálogo.

### 2. Concentración del catálogo vs. agresividad promocional
Tres categorías dominan ampliamente la oferta disponible: **Electronics**, **Home&Kitchen** y **Computers&Accessories**. 

Aunque **HomeImprovement** registra el descuento promedio más alto (~57%), su participación en cantidad de artículos es marginal. El verdadero motor promocional del negocio reside en **Computers&Accessories** y **Electronics**, que combinan un volumen masivo de publicaciones con descuentos promedio superiores al **50%**.

![Cantidad de productos y descuento promedio por categoría](images/eda_categories.png)

### 3. Dispersión de precios en las categorías principales
Al aislar las tres categorías líderes del catálogo, **Electronics** presenta la mayor amplitud de precios y la mediana más elevada, impulsada por artículos de gama alta que superan ampliamente el rango intercuartílico. En contraste, **Computers&Accessories** concentra productos de ticket más accesible pero aplica los descuentos medianos más altos de todo el grupo (~56%).

![Distribución de precios y descuentos en las 3 categorías principales](images/distribucion_top_categorias.png)

### 4. El descuento no garantiza mejores calificaciones ni mayor popularidad
El análisis bivariado y la matriz de correlación desmienten la hipótesis de que rebajar más un producto mejora su percepción o multiplica sus valoraciones:

* La correlación lineal entre el porcentaje de descuento (`discount_percentage`) y la calificación (`rating`) es prácticamente nula (**-0,16**).
* La correlación entre el descuento y la cantidad de reseñas (`rating_count`) es exactamente **0,00**.
* La gran mayoría de los artículos mantiene calificaciones sólidas (entre **3,8 y 4,5 estrellas**) independientemente de si tienen un 10% o un 80% de descuento, lo que indica que las promociones no se utilizan únicamente para liquidar inventario mal valorado.

![Relación entre descuento y calificación y matriz de correlación](images/correlacion_descuento_rating.png)
---

## Tecnologías Utilizadas
* **Python 3.13**

* **Pandas y NumPy:** Limpieza de datos, transformación de tipos, auditoría de métricas y agregaciones.

* **Matplotlib y Seaborn:** Visualización estadística, escalas logarítmicas y matrices de correlación.

* **Jupyter Notebook / VS Code:** Entorno de desarrollo interactivo y documentación.

---

## Estructura del Repositorio

```text
analisis-precios-ecommerce/
├── data/
│   └── raw_amazon.csv                   # Dataset original. Fuente: Kaggle
├── images/
│   ├── correlacion_descuento_rating.png
│   ├── distribucion_top_categorias.png
│   └── eda_categories.png
├── notebooks/
│   └── 01_eda_precios.ipynb             # Código completo, limpieza y visualizaciones
└── README.md
