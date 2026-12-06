# Modelos probabilísticos y sentimiento

**Portafolio de:** Luis Fernando Manzanares Catalán  
Universidad Panamericana · Licenciatura en Matemáticas Aplicadas · 5.º semestre  
Procesamiento de Lenguaje Natural · Módulo 04

[Volver al índice](../README.md) · [VADER y Naive Bayes](01_VADER_y_Naive_Bayes.ipynb) · [Clasificación de lugares](02_Clasificar_lugares_con_Naive_Bayes.ipynb)

## Objetivos

Distinguir el análisis de sentimiento basado en léxico y reglas de la clasificación supervisada de texto. Comprender cómo se estiman las probabilidades de Naive Bayes multinomial, qué problema resuelve el suavizado de Laplace y por qué la evaluación de entrenamiento no sustituye una prueba con documentos nuevos.

## Cuadernos

- [VADER y Naive Bayes](01_VADER_y_Naive_Bayes.ipynb): léxico, clasificación de cine y recetas, frecuencia relativa y propuesta de prueba con suavizado.
- [Clasificar lugares con Naive Bayes](02_Clasificar_lugares_con_Naive_Bayes.ipynb): clasificación de descripciones y selección de plantillas de calaveritas.

## Infografía

![Naive Bayes y VADER: flujo, fórmulas, métricas y limitaciones](infografia.png)

Diseño sugerido para revisión y elaboración personal.

## Fundamentos matemáticos (borrador asistido)

### De las palabras a la probabilidad

Una reseña puede expresarse como un vector de conteos $x=(x_1,\ldots,x_V)$, donde $V$ es el tamaño del vocabulario. Queremos asignarle una clase $c$ (por ejemplo, positiva o negativa). Por el teorema de Bayes,

$$P(c\mid x)=\frac{P(x\mid c)P(c)}{P(x)}.$$

Como $P(x)>0$ es común a todas las clases, basta comparar los numeradores. Suponemos que las posiciones de las palabras son extracciones independientes **condicionadas a la clase**. Si la longitud es $N=\sum_j x_j$ y $\theta_{jc}$ es la probabilidad de observar el término $j$ en esa clase, entonces

$$P(x\mid c,N)=\frac{N!}{\prod_{j=1}^V x_j!}\prod_{j=1}^V\theta_{jc}^{x_j}.$$

Al comparar clases para un documento fijo, el factor multinomial se cancela. En el modelo utilizado en clase no se modela la longitud por separado. El logaritmo, por ser estrictamente creciente, permite sustituir productos de probabilidades pequeñas por sumas:

$$\widehat c=\arg\max_c\left[\log P(c)+\sum_{j=1}^V x_j\log\theta_{jc}\right].$$

### Suavizado y ejemplo

Sea $n_{jc}$ el conteo del término en la clase y $N_c=\sum_j n_{jc}$. Si $\alpha>0$, añadimos pseudoconteos a cada término:

$$\theta_{jc}=\frac{n_{jc}+\alpha}{N_c+\alpha V},\qquad \sum_j\theta_{jc}=1.$$

Con $\alpha=1$ se obtiene Laplace. Si el vocabulario es {café, junta} y los conteos son (8, 2), las probabilidades son $9/12$ y $3/12$. Dos apariciones de café contribuyen $2\log(9/12)$ al puntaje. Si una descripción no contiene términos conocidos, $x=0$ y el posterior coincide con los priors; no hay evidencia léxica para distinguir clases. El modelo supone independencia condicional de posiciones, no independencia marginal entre palabras. Es eficiente, admite matrices dispersas y pierde el orden del texto.

### VADER y evaluación

VADER usa un léxico y reglas de intensidad, negación y puntuación; no aprende de las etiquetas del corpus. Normaliza su puntuación ajustada $s$ como $s/\sqrt{s^2+15}$. `compound` no es una probabilidad. El léxico está orientado al inglés y tiene limitaciones ante ironía y expresiones fuera de dominio.

Para etiquetas reales $y_i$ y predicciones $\widehat y_i$, la exactitud es

$$\operatorname{Acc}=\frac{1}{m}\sum_{i=1}^{m}\mathbf{1}_{\{y_i=\widehat y_i\}}.$$

Con positivos y negativos, también interesa $F_1=2TP/(2TP+FP+FN)$ cuando el denominador no es cero. Una matriz de confusión permite identificar errores por clase. Si una clase domina, la exactitud puede ser engañosa. El valor $8p-4$ usado en clase no tiene la misma escala que la etiqueta ±1; el error absoluto de ambos no mide directamente el desempeño de clasificación.

## Variación experimental y análisis (borrador asistido)

| Actividad | Resultado | Estado |
|---|---:|---|
| Reseñas de cine NLTK | 96.5 % | Salida histórica de entrenamiento |
| Reseñas de recetas UCI (positiva si estrellas ≥ 4) | 87.75 % | Salida histórica de entrenamiento |
| Lugares, leave-one-out | 25 % (2/8) | Ejecutado en la revisión; muestra mínima |
| Lugares, vector sin términos conocidos | 0.25 por clase | Ejecutado; priors uniformes |
| Suavizado y prueba separada del corpus de cine | Pendiente | Código añadido, requiere corpus |

Las primeras dos cifras no estiman generalización y no deben compararse como si fueran un mismo benchmark. El pequeño experimento de lugares muestra que un empate sin términos conocidos no implica una clasificación fiable. Para la prueba de cine se reserva 20 % y se selecciona $\alpha$ por validación cruzada solo en entrenamiento; así se evita ajustar el vocabulario con ejemplos de prueba.

**Aportación personal pendiente:** explicar con ejemplos propios cómo afecta el vocabulario a la predicción; interpretar la matriz de confusión del experimento y la prueba de cine cuando se ejecute; revisar y redactar con palabras propias estas notas y el material visual.

## Reproducción

Desde la raíz del repositorio, instalar las dependencias del proyecto. Para este módulo se necesitan `numpy`, `pandas`, `nltk`, `scikit-learn`, `vaderSentiment`, `ucimlrepo` y Jupyter. En una terminal del entorno Python, si faltan las dependencias del módulo:

```bash
python -m pip install numpy pandas nltk scikit-learn vaderSentiment ucimlrepo jupyter
python -m nltk.downloader movie_reviews stopwords
```

En Colab, ejecutar los comandos de instalación en una celda con `%pip` y el comando de descarga con `!python -m nltk.downloader movie_reviews stopwords`. En VS Code, seleccionar el entorno instalado como kernel. Los corpus `movie_reviews` y `stopwords` se descargan con NLTK; UCI 911 requiere conexión. Conservar `recursos/datos/kite_text.txt` dentro del repositorio original. Ejecutar ambos notebooks desde su carpeta o la raíz.

El segundo cuaderno fue ejecutado completamente durante la revisión. El primero conserva resultados históricos y una sección de frecuencia relativa ejecutada de manera aislada; queda pendiente ejecutarlo de principio a fin. En el entorno local de revisión no están instalados `vaderSentiment` ni `ucimlrepo`, no están disponibles los corpus de NLTK y no se adjuntó `kite_text.txt`.

## Lecturas y créditos

- [scikit-learn · Naive Bayes multinomial](https://scikit-learn.org/stable/modules/naive_bayes.html#multinomial-naive-bayes)
- [NLTK · Corpus](https://www.nltk.org/book/ch02.html)
- [UCI · Recipe Reviews and User Feedback](https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset)
- [Hutto y Gilbert · VADER (2014)](https://doi.org/10.1609/icwsm.v8i1.14550)
- [scikit-learn · Validación cruzada](https://scikit-learn.org/stable/modules/cross_validation.html)

Los cuadernos y sus actividades originales proceden de clase y del material entregado. La ampliación matemática, los comentarios nuevos, los experimentos complementarios y la infografía se identifican como borradores elaborados con asistencia de IA. No se atribuyen a la autoría personal del estudiante y requieren su revisión y aportación conforme a los lineamientos.
