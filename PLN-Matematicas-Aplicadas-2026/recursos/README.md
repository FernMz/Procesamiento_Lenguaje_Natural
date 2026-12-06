# Procedencia de los datos

| Archivo o colección | Procedencia y uso |
|---|---|
| [mi_documento.txt](datos/mi_documento.txt) | Copia de soccer.txt, texto del Mundial utilizado para la vectorización del 2 de septiembre. La salida de clase registra 867 caracteres y dimensión 61. |
| [corpus.txt](datos/corpus.txt) | Archivo local de la tarea 2 del segundo parcial. Contiene 24 líneas no vacías sobre fútbol, cocina y la guerra en Ucrania. |
| [kite_text.txt](datos/kite_text.txt) | Recuperado de la salida que imprimía el archivo completo. Conserva la ortografía visible del ejemplo de cometas trabajado en clase. Véase Lane, Howard y Hapke, *Natural Language Processing in Action*, capítulo sobre frecuencias. |
| [texto_1.txt](datos/texto_1.txt) | Artículo sobre los 49ers, Seattle y Deebo Samuel. Contiene 14 líneas no vacías. [Material del curso](https://blackboard.up.edu.mx/bbcswebdav/internal/courses/AdClassSched_157495/messages/_75996_1/embedded/texto_1.txt). |
| [texto_2.txt](datos/texto_2.txt) | Artículo sobre estudios de encefalopatía en jugadores de la NFL. Contiene 10 líneas no vacías. [Material del curso](https://blackboard.up.edu.mx/bbcswebdav/internal/courses/AdClassSched_157495/messages/_75996_1/embedded/texto_2.txt). |
| [Palabras vacías en español](datos/stopwords_es_spacy.txt) | Copia de las 521 palabras de la [lista de spaCy](https://github.com/explosion/spaCy/blob/master/spacy/lang/es/stop_words.py). Los cuadernos de SVD la leen como dato local. [Licencia MIT](licencias/spaCy-MIT.txt). |
| [SMS Spam Collection](https://raw.githubusercontent.com/justmarkham/pycon-2016-tutorial/master/data/sms.tsv) | El cuaderno de SMS descarga el TSV con sus etiquetas. La [colección original](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) está depositada en UCI. |
| [Reseñas de recetas](https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset) | El cuaderno usa ucimlrepo y el identificador 911. Las reseñas de cine se descargan mediante el corpus movie_reviews de NLTK. |
| [GloVe](https://nlp.stanford.edu/projects/glove/) | La actividad usa gensim.downloader y el modelo glove-wiki-gigaword-100. |
| [Qwen](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct) | Modelo Qwen2.5-3B-Instruct. Las salidas literarias son generaciones del modelo. |
| [IMDb de Keras](https://keras.io/api/datasets/imdb/) | Reseñas de cine codificadas como secuencias enteras. La práctica usa las 5 000 palabras más frecuentes y secuencias de longitud 100. Los datos se descargan mediante Keras. |
| Iris | Ejemplo cargado con sklearn.datasets.load_iris en el cuaderno del perceptrón. |

Los dos textos deportivos se guardaron en UTF-8 tras revertir la lectura incorrecta de sus acentos como Windows-1252. Se conservaron las palabras, los signos y los saltos de línea de los adjuntos.
