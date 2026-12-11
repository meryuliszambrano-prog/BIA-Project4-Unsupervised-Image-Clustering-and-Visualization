# Proyecto 4: Agrupamiento No Supervisado de Imágenes y Visualización

**BIA – Data Analytics and Artificial Intelligence Project** · Willis College
**Estudiante:** Meryulis Zambrano

*English version: [README.md](README.md)*

## Descripción general

> **¿Puede el agrupamiento K-Means descubrir grupos significativos de dígitos escritos a mano parecidos sin que se le diga qué dígito representa cada imagen?**

En el Proyecto 3 usé **aprendizaje supervisado**: los modelos aprendieron con ejemplos donde ya se conocía la respuesta correcta (Buy, Sell o Hold). En este proyecto uso **aprendizaje no supervisado**. K-Means recibe solo los valores de los píxeles de imágenes de dígitos escritos a mano, sin etiquetas, y tiene que descubrir por sí solo grupos de imágenes parecidas. Las etiquetas reales de los dígitos se usan solo **después** de agrupar, para interpretar lo que encontró el algoritmo.

```
Imágenes (solo píxeles) → K-Means → Clusters → Comparar con los dígitos reales → Interpretar
```

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Project4_MeryulisZambrano.ipynb` | Notebook principal (inglés): código, resultados, gráficos y respuestas |
| `Project4_MeryulisZambrano_ES.ipynb` | Versión en español del notebook |
| `Project4_MeryulisZambrano.pdf` | El notebook completo exportado como PDF |
| `README.md` / `README_ES.md` | Este archivo (inglés y español) |

## Datos

- **MNIST**, dígitos escritos a mano: 70,000 imágenes en escala de grises de los dígitos 0–9, cada una de 28 × 28 píxeles (784 variables).
- Se carga directamente con la función `fetch_openml("mnist_784")` de Scikit-learn. No hace falta descargarlo manualmente.
- Fuente: [MNIST 784 en OpenML](https://www.openml.org/d/554)

## Metodología

### 1. Explorar y preparar las imágenes
- Revisé el tamaño, el tipo de dato y el rango de los píxeles (0–255)
- Mostré imágenes de ejemplo, incluidos 10 ejemplos de cada dígito, para ver lo distinto que escriben las personas
- Revisé la distribución de los dígitos y de los valores de los píxeles
- **Normalicé** los píxeles al rango 0–1

### 2. Agrupamiento con K-Means
- Usé una muestra aleatoria de **10,000 imágenes** con una semilla fija (`random_state=42`)
- **Método del codo:** comparé K = 5, 10 y 15 (como se pide) y cada K de 2 a 15, con el **coeficiente de silueta** como comprobación adicional
- Entrené el modelo final con **K = 10** y revisé el tamaño de los clusters

### 3. Entender los clusters
- Mostré los **centroides** (la imagen promedio de cada cluster)
- Mostré 10 imágenes al azar de cada cluster

### 4. Comparar con los dígitos reales
- **Tabla cruzada** y **mapa de calor** de clusters vs. dígitos reales
- **Pureza** de cada cluster: el porcentaje de imágenes que pertenecen a su dígito principal

### 5. Visualización
- **PCA** para reducir las 784 variables a 2 dimensiones, con color por cluster y, para comparar, por dígito real
- **t-SNE** (extensión opcional) con 3,000 imágenes, comparado con PCA

### 6. Predecir imágenes nuevas
- Asigné imágenes **no usadas para entrenar** a los clusters existentes
- Validé los clusters con **5,000 imágenes nuevas**

## Hallazgos principales

<!-- Completar después de ejecutar el notebook -->
- *K elegido y forma de la curva del codo*
- *Clusters que corresponden claramente a un dígito, y su pureza*
- *Dígitos que K-Means confundió (por ejemplo, 4 y 9, o 3, 5 y 8)*
- *Pureza total en la muestra de entrenamiento y en las imágenes nuevas*
- *Lo que muestran PCA y t-SNE*

## Limitaciones
- K-Means compara las imágenes **píxel por píxel**, así que no reconoce formas: el mismo dígito escrito con otra inclinación o en otra posición le puede parecer muy distinto.
- El número de clusters **se debe elegir de antemano**, y el codo no siempre es claro.
- Supone clusters redondos y de tamaño parecido, pero los grupos de dígitos escritos a mano pueden tener formas irregulares.
- Los clusters no tienen nombre: interpretarlos fue posible solo porque las etiquetas estaban disponibles después.

## Supervisado vs. no supervisado

| | Proyecto 3 (supervisado) | Proyecto 4 (no supervisado) |
|---|---|---|
| Variable objetivo | Sí: Buy, Sell o Hold | No: las etiquetas no se usan para entrenar |
| Objetivo | Predecir una respuesta conocida | Descubrir grupos de imágenes parecidas |
| Modelos | Regresión Logística, Random Forest, SVM | K-Means |
| Resultado | Una clase predicha | Un número de cluster que hay que interpretar |

## Herramientas
Python · NumPy · Pandas · Matplotlib · scikit-learn (KMeans, PCA, t-SNE) · Google Colab · GitHub

## Cómo ejecutarlo
1. Abre el notebook en Google Colab.
2. Ejecuta todas las celdas (**Runtime → Run all**). El dataset se descarga automáticamente. El método del codo y t-SNE tardan unos minutos.

---
*Se usaron herramientas de IA (Claude) como apoyo en el desarrollo y revisión del código, las visualizaciones y la redacción del informe.*
