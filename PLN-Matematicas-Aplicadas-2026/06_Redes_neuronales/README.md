# Redes neuronales

[Volver al índice](../README.md)

## Cuadernos

- [Perceptron XOR y AND](01_Perceptron_XOR_y_AND.ipynb)
- [Comparacion CNN RNN en texto](02_Comparacion_CNN_RNN_en_texto.ipynb)

- [CNN 1D y sentimiento en IMDb · 11 de noviembre](03_CNN_1D_sentimiento_IMDb.ipynb)

## Notas de estudio

Un perceptrón decide con un umbral sobre $w^\top x+b$. AND admite esa separación. En XOR los segmentos que unen los ejemplos de cada clase se cruzan. La capa oculta con activación no lineal del ejercicio permite construir una frontera más flexible.

En una CNN de texto, un filtro de anchura $r$ comparte pesos en todas las ventanas: $a_t=\phi(b+\sum_{j=0}^{r-1}w_j^\top e_{t+j})$. Un máximo global detecta la presencia de un patrón local y pierde información sobre su posición exacta.

En una RNN simple, $h_t=\tanh(W e_t+U h_{t-1}+b)$. El resultado depende del orden, y el gradiente debe atravesar varias actualizaciones para incorporar señales lejanas. La comparación complementaria usa las mismas frases de entrenamiento para ambas arquitecturas y reserva dos sustantivos para la prueba. Acertar con cuatro plantillas no basta para establecer generalización lingüística.

## Infografía

![Resumen visual de Redes neuronales](infografia.png)

## Lecturas y créditos

- [Keras · Clasificación de texto con convoluciones](https://keras.io/examples/nlp/text_classification_from_scratch/)
- [Keras · SimpleRNN](https://keras.io/api/layers/recurrent_layers/simple_rnn/)
