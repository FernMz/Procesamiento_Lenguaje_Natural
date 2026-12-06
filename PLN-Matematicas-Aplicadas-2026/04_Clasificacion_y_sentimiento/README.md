# Clasificación y sentimiento

[Volver al índice](../README.md)

## Cuadernos

- [VADER y Naive Bayes](01_VADER_y_Naive_Bayes.ipynb)
- [Clasificar lugares con Naive Bayes](02_Clasificar_lugares_con_Naive_Bayes.ipynb)

## Notas de estudio

Para una clase $c$, un vocabulario de $V$ términos y conteos $x_j$, el modelo multinomial ordena las clases mediante

$$
\log P(c)+\sum_{j=1}^V x_j\log\theta_{jc},\qquad
\theta_{jc}=\frac{n_{jc}+\alpha}{\sum_t n_{tc}+\alpha V}.
$$

Aquí $n_{jc}$ cuenta las apariciones del término $j$ en la clase. El modelo trata las posiciones como extracciones condicionalmente independientes dada la clase. Con $\alpha=1$, un término del vocabulario que no apareció en esa clase conserva probabilidad positiva.

**Ejemplo.** Si una clase contiene 8 apariciones de «café» y 2 de «junta», sus probabilidades suavizadas con ese vocabulario son $9/12$ y $3/12$. Dos apariciones de «café» suman dos veces $\log(9/12)$ al puntaje.

En las reseñas de cine, la exactitud de entrenamiento guardada es 0.965. La actividad de recetas usa un umbral de cuatro estrellas y registra 87.75 % sobre sus propios datos de ajuste. El puntaje continuo $8p-4$ tampoco tiene las unidades de una etiqueta binaria. Para estimar generalización hacen falta ejemplos reservados.

## Infografía

![Resumen visual de Clasificación y sentimiento](infografia.png)

## Lecturas y créditos

- [scikit-learn · Naive Bayes multinomial](https://scikit-learn.org/stable/modules/naive_bayes.html#multinomial-naive-bayes)
- [UCI · Recipe Reviews and User Feedback](https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset)
- [Hutto y Gilbert · VADER](https://doi.org/10.1609/icwsm.v8i1.14550)
