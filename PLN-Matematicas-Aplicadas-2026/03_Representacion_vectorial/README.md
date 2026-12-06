# Representación vectorial y similitud

**Portafolio:** Luis Fernando Manzanares Catalán  
**Universidad Panamericana · Licenciatura en Matemáticas Aplicadas · 5.º semestre**  
**Asignatura:** Procesamiento de Lenguaje Natural

[Volver al índice](../README.md)

## Objetivo

Estudiar cómo una colección de textos se transforma en objetos de álgebra lineal y cómo la elección de representación determina qué diferencias y semejanzas pueden detectar los algoritmos. El módulo reúne las prácticas de clase y ampliaciones de estudio asistidas por IA; estas últimas requieren revisión y elaboración personal conforme a los lineamientos de autoría.

## Cuadernos

| Cuaderno | Contenido |
|---|---|
| [01. Bolsa de palabras y producto punto](01_Bolsa_de_palabras_y_producto_punto.ipynb) | Tokenización, conteos, producto interno y bigramas. |
| [02. Vector de frecuencias relativas](02_Vector_de_frecuencias_relativas.ipynb) | Léxico, normalización y geometría de documentos. |
| [03. One-hot y memoria](03_One_hot_y_memoria.ipynb) | Base canónica, matrices densas y dispersas. |
| [04. Analogías con GloVe](04_Analogias_con_GloVe.ipynb) | Vectores densos, analogías y límites de cobertura. |
| [05. Sinónimos, TF-IDF, LSA y spaCy](05_Sinonimos_TFIDF_LSA_y_spaCy.ipynb) | Comparación léxica y semántica; sensibilidad al rango. |

## Infografía

![Representación vectorial, métricas y comparación de modelos](infografia.png)

*Propuesta visual asistida por IA. Las cifras de la derecha provienen de las salidas guardadas de la práctica de sinónimos.*

## 1. Del documento al vector

Sea $V=\{w_1,\ldots,w_N\}$ el vocabulario común de un corpus. Para cada documento $d$, definimos $c_i(d)$ como el número de apariciones de $w_i$ y construimos la representación Bag-of-Words:

$$x_d=(c_1(d),\ldots,c_N(d))\in\mathbb N_0^N.$$

Una representación binaria reemplaza cada coordenada por $\mathbf{1}_{\{c_i(d)>0\}}$. A diferencia del conteo, no distingue una aparición de cien. Si el corpus tiene $D$ documentos, apilamos sus vectores como filas de $X\in\mathbb R^{D\times N}$; cada columna corresponde al mismo término en todos los documentos.

Un $n$-grama es una secuencia de $n$ tokens consecutivos. Los bigramas distinguen «no sirve» de «sirve no», aunque ambas frases tienen los mismos unigramas. Esta representación conserva orden local a cambio de incrementar el número de características. El orden global y el contexto siguen siendo limitados.

## 2. Frecuencia relativa y TF-IDF

Si $n_d=\sum_i c_i(d)>0$, el vector de frecuencias relativas es

$$p_i(d)=\frac{c_i(d)}{n_d},\qquad \sum_{i=1}^N p_i(d)=\frac{\sum_i c_i(d)}{n_d}=1.$$

Por tanto, $p(d)$ pertenece al simplex de probabilidad de dimensión $N-1$. Multiplicar todos los conteos por una constante positiva no cambia este vector. La normalización pierde información sobre la longitud, pero permite comparar proporciones. Si no quedan tokens, esta división no está definida.

Para distinguir palabras frecuentes en un documento de las comunes en todo el corpus, se usa TF-IDF. Sea $\mathrm{df}_i$ el número de documentos que contienen $w_i$. Con el suavizado predeterminado de scikit-learn:

$$\mathrm{idf}_i=1+\log\left(\frac{1+D}{1+\mathrm{df}_i}\right),\qquad u_{di}=c_i(d)\mathrm{idf}_i.$$

Por defecto, `TfidfVectorizer` normaliza las filas no nulas por su norma euclidiana. Los términos presentes en pocos documentos reciben mayor peso IDF; esto no significa necesariamente que sean semánticamente más importantes. Un vocabulario aprendido de un corpus pequeño puede no cubrir las palabras de nuevos documentos.

## 3. Comparación geométrica

Para $x,y\in\mathbb R^N$, el producto interno y la distancia euclidiana son

$$\langle x,y\rangle=\sum_i x_i y_i,\qquad d_2(x,y)=\sqrt{\sum_i(x_i-y_i)^2}.$$

El producto punto mide coincidencia ponderada, pero también crece con la magnitud de los vectores. Si $x,y\ne0$, la similitud del coseno elimina ese efecto:

$$s(x,y)=\frac{\langle x,y\rangle}{\|x\|_2\|y\|_2}.$$

**Justificación del intervalo.** Por Cauchy–Schwarz, $|\langle x,y\rangle|\leq\|x\|_2\|y\|_2$. Dividiendo por el producto positivo de las normas se obtiene $-1\leq s(x,y)\leq1$. Si los vectores tienen coordenadas no negativas, el intervalo se reduce a $[0,1]$. En vectores densos con signos pueden aparecer valores negativos. El coseno no está matemáticamente definido para vectores nulos.

Si $a,b>0$, entonces $s(ax,by)=s(x,y)$. Para vectores unitarios $u,v$, al desarrollar el cuadrado de la norma resulta

$$\|u-v\|_2^2=2-2\langle u,v\rangle=2(1-s(u,v)).$$

Esto explica por qué la distancia euclidiana y el coseno inducen el mismo orden de proximidad cuando se comparan vectores unitarios. No ocurre necesariamente para vectores sin normalizar.

### Otras métricas y medidas

Para conjuntos de términos $A,B$ con unión no vacía, el índice de Jaccard es $J(A,B)=|A\cap B|/|A\cup B|$. No cuenta multiplicidades. La distancia de Levenshtein mide el número mínimo de inserciones, eliminaciones y sustituciones de costo unitario para transformar una secuencia en otra. Si $E(i,j)$ es el costo entre los prefijos de longitudes $i,j$, entonces

$$E(i,j)=\min\{E(i-1,j)+1,\ E(i,j-1)+1,\ E(i-1,j-1)+\mathbf{1}_{\{a_i\ne b_j\}}\},$$

con $E(i,0)=i$ y $E(0,j)=j$. Por ejemplo, «casa» y «cosa» distan una sustitución. Es útil para errores ortográficos, no para identificar por sí sola sinonimia.

**Ejemplo.** Con vocabulario (café, libro), $x=(2,1)$ e $y=(1,2)$ tienen producto punto 4, coseno $4/5$, distancia euclidiana $\sqrt 2$ y Jaccard 1. Cada medida responde a una pregunta diferente. El coseno es una similitud, no una distancia métrica en general.

## 4. One-hot y costo de almacenamiento

El token $w_i$ puede representarse por el vector canónico $e_i$, cuya única coordenada no nula es la $i$-ésima. Por ello $\langle e_i,e_j\rangle=0$ si $i\ne j$: palabras distintas son ortogonales incluso si son sinónimas. Una matriz con $m$ posiciones de tokens y vocabulario de tamaño $N$ requiere $mN$ celdas densas, aunque solo tiene $m$ unos. Las matrices dispersas almacenan los no ceros y sus índices, reduciendo el costo para vocabularios grandes.

En la práctica de 3 000 libros, 3 500 oraciones por libro y 15 palabras por oración, $m=157\,500\,000$. Con $N=10^6$ y cuatro bytes por celda, el costo es $6.3\times10^{14}$ bytes: **630 TB decimales o 572.98 TiB**. No se necesita reservar esa memoria para estimarla.

## 5. Vectores densos y semántica

Word2Vec y GloVe aprenden vectores densos a partir de usos de las palabras en corpus. GloVe aprovecha estadísticas globales de coocurrencia; Word2Vec aprende representaciones mediante objetivos predictivos. No se trata de la misma arquitectura. La práctica usa GloVe de 100 dimensiones mediante Gensim. La semejanza de direcciones puede reflejar asociaciones lingüísticas; una analogía como «king − man + woman» se evalúa buscando vecinos y no constituye una identidad matemática ni evidencia de comprensión.

Para representar un documento mediante vectores de palabras, puede usarse el promedio $z_d=\frac{1}{m}\sum_{i=1}^m v(w_i)$, donde $m>0$ es el número de tokens con vector disponible. Este promedio pierde orden y puede mezclar sentidos; además, su calidad depende del modelo y su dominio de entrenamiento.

LSA, por otro lado, aprende una proyección a partir de la propia matriz documento-término. Si $X=U\Sigma V^T$, la representación de rango $k$ es $Z=XV_k=U_k\Sigma_k$ para la SVD exacta. La proyección puede acercar documentos conectados mediante coocurrencias, pero también eliminar distinciones. El desarrollo del error de reconstrucción se retoma en el módulo 05.

## 6. Experimentos y lectura de resultados

Los experimentos siguientes son ampliaciones asistidas y se ejecutaron con datos pequeños o los datos existentes del repositorio.

| Experimento | Resultado comprobado |
|---|---|
| Presencia vs. conteo, café/libro | Coseno 1 frente a 0.8. |
| Orden de «no sirve» y «sirve no» | Coseno 1 con unigramas y 0 con bigramas. |
| Repetición de un documento | Frecuencias relativas idénticas y coseno 1; cambian los conteos. |
| One-hot de 10 × 10 | 400 bytes densos (int32) y 124 bytes CSR en esta ejecución. |
| Analogía geométrica sintética | Consulta (2,2), cosenos 1, 0.7071 y aproximadamente 0; no son vectores GloVe. |
| Sinónimos con LSA | TF-IDF 0, LSA de rango 3 igual a 1; rango 4 aproximadamente −0.0703 y rango 5 aproximadamente 0. |
| Sin documentos puente | Coseno aproximadamente 0 con rango 2. |

La salida histórica de spaCy de la práctica registra 0.803 (redondeado), pero el modelo no estuvo disponible para repetirla. La salida histórica de GloVe registra 0.7508 para `king`–`queen` y 0.2668 para `king`–`apple`; no se verificó de nuevo.

### Reflexión analítica asistida

El experimento de rango muestra que una similitud alta no es una propiedad independiente del espacio donde se representa el documento. En el corpus de cinco frases, la proyección a tres componentes aproxima ambos documentos en la misma dirección, pero al recuperar las cinco componentes se recupera aproximadamente su ortogonalidad original. Quitar documentos puente también elimina la asociación en este ejemplo. Por ello, no sería adecuado interpretar el 1 como demostración de equivalencia semántica: la elección de corpus y dimensión es parte del modelo. En una búsqueda real, se debería evaluar la recuperación sobre consultas etiquetadas y documentos no utilizados para seleccionar los parámetros.

Para elaborar una aportación personal, el estudiante puede escoger un nuevo par de frases, justificar sus documentos puente, predecir qué ocurrirá con cada rango y contrastarlo con el notebook 05. También puede explicar qué representación elegiría para distinguir repeticiones y negaciones.

## 7. Reproducibilidad

Ejecutar desde la raíz del repositorio o desde esta carpeta. El notebook 02 utiliza `../recursos/datos/mi_documento.txt`, ya incluido en el repositorio original; el código busca esa carpeta en los directorios ascendentes. Para las listas españolas alternativas se utiliza `recursos/datos/stopwords_es_spacy.txt` si está disponible. No se requiere GPU.

Instalar las dependencias y recursos en un entorno de Python/Jupyter o Google Colab:

```bash
pip install numpy pandas scipy scikit-learn matplotlib nltk spacy gensim vaderSentiment
python -m nltk.downloader stopwords
python -m spacy download es_core_news_md
```

En Colab anteponer `!` a los comandos de terminal. Para permitir la descarga inicial de GloVe, ejecutar antes de las celdas de carga:

```python
import os
os.environ['PLN_DESCARGAR_GLOVE'] = '1'
```

El modelo se descarga mediante `gensim.downloader`; puede requerir varios cientos de MB de almacenamiento y conexión a internet. Después de instalar recursos, reiniciar el kernel y ejecutar cada notebook de principio a fin, guardar y comprobar las salidas en GitHub.

**Validación disponible:** 44 celdas de código ejecutadas sin excepciones. GloVe, VADER y el modelo `es_core_news_md` no estaban instalados; las celdas correspondientes informan de su estado, no simulan resultados. NLTK no tenía el corpus `stopwords`, por lo que se usaron alternativas identificadas en las salidas: scikit-learn para inglés y la lista de spaCy del repositorio para español. Las cifras de filtrado pueden cambiar con la lista original de NLTK. Queda pendiente la ejecución de esas ramas con las dependencias originales.

## Lecturas y créditos

- Material y enunciados de las prácticas del curso de PLN, Universidad Panamericana.
- [scikit-learn · Extracción de características de texto](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction)
- [scikit-learn · TruncatedSVD](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html)
- [Pennington, Socher y Manning · GloVe (2014)](https://aclanthology.org/D14-1162/)
- [Gensim · KeyedVectors](https://radimrehurek.com/gensim/models/keyedvectors.html)
- [spaCy · Vectores y similitud](https://spacy.io/usage/linguistic-features#vectors-similarity)
- [SciPy · Matrices CSR](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csr_matrix.html)
- [NLTK · Processing Raw Text](https://www.nltk.org/book/ch03.html)

Las correcciones, explicaciones nuevas, experimentos y propuesta visual fueron preparados con asistencia de IA. El nombre identifica al responsable del portafolio, no atribuye automáticamente la autoría personal de las ampliaciones.
