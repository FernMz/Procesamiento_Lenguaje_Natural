# Representación vectorial y similitud

[Volver al índice](../README.md)

## Cuadernos

- [Bolsa de palabras y producto punto](01_Bolsa_de_palabras_y_producto_punto.ipynb)
- [Vector de frecuencias relativas](02_Vector_de_frecuencias_relativas.ipynb)
- [One hot y memoria](03_One_hot_y_memoria.ipynb)
- [Analogias con GloVe](04_Analogias_con_GloVe.ipynb)
- [Sinonimos TFIDF LSA y spaCy](05_Sinonimos_TFIDF_LSA_y_spaCy.ipynb)

## Notas de estudio

Dado un vocabulario de $N$ términos, cada documento $d$ tiene vector de conteos $x_d\in\mathbb N_0^N$. Para $n_d=\sum_j x_{dj}>0$, las coordenadas del vector $x_d/n_d$ suman uno. Un bigrama añade una coordenada por par consecutivo. Así, «no sirve» conserva una relación que dos unigramas por separado pueden perder.

El vectorizador de scikit-learn usa por defecto $\mathrm{idf}_j=1+\log((1+D)/(1+\mathrm{df}_j))$, donde $D$ es el número de documentos. Multiplica los conteos por este peso y normaliza cada fila en norma dos. Para vectores no nulos, $\cos(x,y)=\langle x,y\rangle/(\|x\|_2\|y\|_2)$. Multiplicar uno por una constante positiva conserva el ángulo.

**Ejemplo.** Con vocabulario (café, libro), los documentos (2,1) y (1,2) tienen producto punto 4, coseno $4/5$ y distancia euclidiana $\sqrt 2$. Sus conjuntos de términos coinciden, por lo que Jaccard vale 1. Levenshtein se aplica a secuencias: entre «casa» y «cosa» cuesta una sustitución.

La tarea con sinónimos registra cosenos de 0.000, 1.000 y 0.803 para TF-IDF, LSA y los vectores de spaCy. El segundo resultado depende de los tres documentos puente y del rango elegido.

## Infografía

![Resumen visual de Representación vectorial y similitud](infografia.png)

## Lecturas y créditos

- [scikit-learn · Extracción de características de texto](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction)
- [Pennington, Socher y Manning · GloVe](https://aclanthology.org/D14-1162/)
