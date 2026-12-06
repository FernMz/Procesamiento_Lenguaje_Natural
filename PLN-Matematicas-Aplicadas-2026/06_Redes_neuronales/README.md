# Redes neuronales

**Portafolio:** Luis Fernando Manzanares Catalán · Universidad Panamericana · Matemáticas Aplicadas · 5.º semestre · PLN

[Volver al índice](../README.md)

## Cuadernos

- [Perceptron XOR y AND](01_Perceptron_XOR_y_AND.ipynb)
- [Comparacion CNN RNN en texto](02_Comparacion_CNN_RNN_en_texto.ipynb)

- [CNN 1D y sentimiento en IMDb · 11 de noviembre](03_CNN_1D_sentimiento_IMDb.ipynb)

## Notas de estudio

Un perceptrón decide con un umbral sobre $w^\top x+b$. AND admite esa separación. En XOR los segmentos que unen los ejemplos de cada clase se cruzan. La capa oculta con activación no lineal del ejercicio permite construir una frontera más flexible.

En una CNN de texto, un filtro de anchura $r$ comparte pesos en todas las ventanas: $a_t=\phi(b+\sum_{j=0}^{r-1}w_j^\top e_{t+j})$. Un máximo global detecta la presencia de un patrón local y pierde información sobre su posición exacta.

En una RNN simple, $h_t=\tanh(W e_t+U h_{t-1}+b)$. El resultado depende del orden, y el gradiente debe atravesar varias actualizaciones para incorporar señales lejanas. La comparación complementaria usa las mismas frases de entrenamiento para ambas arquitecturas y reserva dos sustantivos para la prueba. Acertar con cuatro plantillas no basta para establecer generalización lingüística.

## Ampliación matemática

### Perceptrón y redes densas
Para $x,w\in\mathbb R^d$, la decisión es $\hat y=H(w^\top x+b-\theta)$, donde $H$ es el escalón con valor 1 en cero. La actualización con tasa $\eta>0$ es $w\leftarrow w+\eta(y-\hat y)x$ y $b\leftarrow b+\eta(y-\hat y)$. La frontera es afín. AND se separa mediante $x_1+x_2=1.5$; XOR no, porque los segmentos de las dos clases comparten el punto medio $(1/2,1/2)$. Una función afín no puede asignar signos opuestos a ese mismo punto por interpolación. La capa oculta no lineal permite transformar el espacio. El notebook incluye una construcción explícita de XOR con el término $x_1x_2$.

Para una salida sigmoide $p=(1+e^{-z})^{-1}$, la pérdida binaria es $-y\log p-(1-y)\log(1-p)$. Su derivada respecto de $z$ es $p-y$, lo que relaciona la actualización con el error. Una capa densa de $d$ entradas y $m$ salidas tiene $(d+1)m$ parámetros.

### CNN y RNN
La convolución comparte pesos entre posiciones y extrae patrones locales. El máximo global conserva una activación por filtro. En la práctica IMDb se usan 5000 índices, embeddings de 128 dimensiones, 16 filtros de anchura 3, máximo global, 250 unidades densas, dropout y salida sigmoide. El cálculo adicional verifica 650661 parámetros. El padding no equivale a palabras reales; el truncamiento puede eliminar información. Una RNN comparte sus matrices de transición a lo largo de la secuencia. El producto de jacobianos en la retropropagación puede atenuar o amplificar los gradientes. Ambas arquitecturas tienen limitaciones: la CNN con máximo global pierde ubicación y la RNN simple puede tener dificultad con dependencias largas.

### Reflexión analítica y experimentos asistidos
Los tres experimentos independientes verifican una representación no lineal de XOR, comparan máximo local y estado recurrente sobre dos secuencias permutadas, y calculan parámetros de la CNN. La comparación de frases de clase utiliza 24 ejemplos de entrenamiento y 8 de prueba; cuatro plantillas repetidas no bastan para medir generalización. Para IMDb, se recomienda reservar una validación del entrenamiento y evaluar en test solo al final. La probabilidad sigmoide no garantiza calibración.

## Reproducción
En Colab instalar, si es necesario, `tensorflow`, `keras`, `numpy`, `scikit-learn`, `matplotlib` y `seaborn`. Ejecutar desde el inicio. IMDb se descarga mediante `keras.datasets.imdb.load_data`; necesita conexión y espacio local. Las salidas de clase se mantienen; TensorFlow no está instalado en el entorno de revisión, por lo que los entrenamientos originales están pendientes de nueva ejecución. Los tres experimentos independientes sí se ejecutaron. No se requieren datos externos para ellos.

**Créditos:** material de clase conservado; ampliaciones, experimentos e infografía como propuestas asistidas por IA, pendientes de elaboración personal conforme a los lineamientos.

## Infografía

![Resumen visual de Redes neuronales](infografia.png)

## Lecturas y créditos

- [Keras · Clasificación de texto con convoluciones](https://keras.io/examples/nlp/text_classification_from_scratch/)
- [Keras · SimpleRNN](https://keras.io/api/layers/recurrent_layers/simple_rnn/)
