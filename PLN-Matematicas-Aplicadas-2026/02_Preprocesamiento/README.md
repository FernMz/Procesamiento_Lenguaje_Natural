# Preprocesamiento y morfología

[Volver al índice](../README.md)

## Cuadernos

- [Tokenizacion y etiquetas POS](01_Tokenizacion_y_etiquetas_POS.ipynb)

## Notas de estudio

Sea $T$ una transformación de normalización. La relación $x\sim y$ si $T(x)=T(y)$ es reflexiva, simétrica y transitiva por las propiedades de la igualdad. Así, “Hola” y “hola” pertenecen a la misma clase si $T$ pasa a minúsculas. Usar esa clase como unidad reduce las formas que entran al vocabulario, a costa de perder distinciones como el nombre propio “Rosa”.

La tokenización determina las unidades que se cuentan. Un stemmer elimina afijos según reglas y puede producir una raíz que no es una palabra. Un lematizador busca la forma de diccionario y puede apoyarse en información gramatical. En «ella vino», el contexto ayuda a distinguir *venir* del sustantivo *vino*.

En el ejemplo de Sherlock Holmes, NLTK separa oraciones y spaCy asigna categorías gramaticales a las palabras de la segunda oración. En una aplicación de sentimiento, retirar «no» como palabra vacía puede invertir el significado que el modelo atribuye a una reseña.

## Infografía

![Resumen visual de Preprocesamiento y morfología](infografia.png)

## Lecturas y créditos

- [Bird, Klein y Loper · Processing Raw Text](https://www.nltk.org/book/ch03.html)
- [spaCy · Linguistic Features](https://spacy.io/usage/linguistic-features)
