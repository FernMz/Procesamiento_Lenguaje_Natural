# Portafolio de Procesamiento de Lenguaje Natural

**Luis Fernando Manzanares Catalán** · Licenciatura en Matemáticas Aplicadas · Universidad Panamericana · 5.º semestre, 2026.

El portafolio reúne prácticas sobre reconocimiento por reglas, preparación de texto, representación vectorial, clasificación y modelos neuronales. El recorrido conecta el código con tres preguntas matemáticas: qué información conserva una representación, cómo se mide la semejanza y qué conclusiones permite un experimento.

## Objetivos de aprendizaje

- Organizar los cuadernos del curso como un portafolio temático y reproducible.
- Relacionar los algoritmos de PLN con teoría de conjuntos, álgebra lineal, probabilidad y optimización.
- Comparar representaciones del texto, métricas de similitud, clasificadores y modelos neuronales, atendiendo a sus supuestos y limitaciones.
- Interpretar los resultados experimentales mediante ejemplos, visualizaciones y argumentos matemáticos.

## Tabla de contenidos

- [Módulos e infografías](#módulos-e-infografías)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Inventario de cuadernos y verificación](#inventario-y-verificación)
- [Referencias y autoría](#referencias-y-autoría)

## Módulos e infografías

| Bloque | Infografía |
|---|---|
| [1. Fundamentos de IA y PLN](01_Fundamentos/README.md) | [Ver figura](01_Fundamentos/infografia.png) |
| [2. Preprocesamiento y morfología](02_Preprocesamiento/README.md) | [Ver figura](02_Preprocesamiento/infografia.png) |
| [3. Representación vectorial y similitud](03_Representacion_vectorial/README.md) | [Ver figura](03_Representacion_vectorial/infografia.png) |
| [4. Clasificación y sentimiento](04_Clasificacion_y_sentimiento/README.md) | [Ver figura](04_Clasificacion_y_sentimiento/infografia.png) |
| [5. SVD, PCA y análisis semántico latente](05_SVD_y_LSA/README.md) | [Ver figura](05_SVD_y_LSA/infografia.png) |
| [6. Redes neuronales](06_Redes_neuronales/README.md) | [Ver figura](06_Redes_neuronales/infografia.png) |
| [7. Generación de texto con Qwen](07_Generacion_con_Qwen/README.md) | [Ver figura](07_Generacion_con_Qwen/infografia.png) |


## Instalación y ejecución

### Requisitos técnicos

Python 3.11 (recomendado), Git, acceso a Internet para descargar modelos y corpus, y JupyterLab o VS Code con las extensiones Python y Jupyter. Para el laboratorio de Qwen se requiere un entorno con GPU compatible con CUDA y memoria suficiente para el modelo. Las versiones de las bibliotecas se especifican en [requirements.txt](requirements.txt).

### Entorno local (JupyterLab o VS Code)

En GitHub, copia la URL HTTPS del repositorio desde **Code**. En estos comandos, sustituye `URL_HTTPS` por esa dirección.

```bash
git clone URL_HTTPS PLN-Matematicas-Aplicadas-2026
cd PLN-Matematicas-Aplicadas-2026
python -m venv .venv
```

Activa el entorno con `source .venv/bin/activate` en macOS/Linux o `.venv\Scripts\Activate.ps1` en PowerShell. Se sugiere Python 3.11. Instala las dependencias y los recursos lingüísticos antes de abrir JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m pip check
python -m nltk.downloader punkt punkt_tab stopwords movie_reviews vader_lexicon
python -m spacy download en_core_web_sm
python -m spacy download es_core_news_md
python -m jupyterlab
```

En VS Code, selecciona el kernel de ese entorno, abre un cuaderno y ejecuta todas las celdas en orden. Los datos locales se leen desde `recursos/datos/`. La primera descarga de GloVe o Qwen requiere conexión a Internet y espacio para los pesos. El laboratorio de Qwen exige GPU con CUDA.

### Google Colab

Para trabajar con Qwen, selecciona **Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU**. Abre el cuaderno correspondiente desde GitHub y ejecuta una celda de preparación antes de las prácticas (sustituye `URL_HTTPS` por la URL del repositorio):

```python
!git clone URL_HTTPS /content/PLN-Matematicas-Aplicadas-2026
%cd /content/PLN-Matematicas-Aplicadas-2026
```

Instala las dependencias necesarias que no estén disponibles en Colab, consultando `requirements.txt`, y descarga los recursos de NLTK y los modelos de spaCy indicados arriba cuando el cuaderno los utilice. Evita sustituir indiscriminadamente las versiones de PyTorch y CUDA preinstaladas. Reinicia el entorno si una instalación lo requiere y comprueba que el directorio de trabajo siga siendo el correcto. Abrir un cuaderno individual en Colab no copia los corpus.

### Datos, ejecución y conservación de resultados

Consulta [recursos y procedencia de datos](recursos/README.md) antes de ejecutar prácticas que utilizan archivos externos. En cada cuaderno, selecciona el kernel adecuado, reinícialo, ejecuta todas las celdas en orden y guarda el archivo `.ipynb` con sus salidas, tablas y gráficas. No borres las salidas antes de publicar. Las ejecuciones con modelos descargables o entrenamiento neuronal pueden depender del entorno y de las semillas aleatorias; no se garantiza una reproducción idéntica de los resultados estocásticos.

El estado de ejecución registrado en el inventario distingue los cuadernos ya ejecutados de aquellos cuya validación sigue pendiente.

## Inventario y verificación

La tabla recoge el estado de ejecución registrado durante la preparación del portafolio. Las salidas de clase se conservan como registro de la ejecución original. Las celdas corregidas que requieren una ejecución nueva se señalan por separado.

| Módulo | Cuaderno | Archivo de origen | Verificación |
|---|---|---|---|
| 1 | [Saludos con expresiones regulares](01_Fundamentos/01_Saludos_con_expresiones_regulares.ipynb) | Luis_Fernando_Manzanares_Catalán.ipynb | Ejecutado de principio a fin. |
| 2 | [Tokenizacion y etiquetas POS](02_Preprocesamiento/01_Tokenizacion_y_etiquetas_POS.ipynb) | Luis Fernando Manzanares Catalán.ipynb | Salidas de clase. Falta repetir la ejecución completa. |
| 3 | [Bolsa de palabras y producto punto](03_Representacion_vectorial/01_Bolsa_de_palabras_y_producto_punto.ipynb) | Catalán_19_08_2026.ipynb | Salidas de clase. Falta repetir la ejecución completa. |
| 3 | [Vector de frecuencias relativas](03_Representacion_vectorial/02_Vector_de_frecuencias_relativas.ipynb) | Ejercicio_02_09_26_LFMC.ipynb | Salidas de clase. Falta repetir la ejecución completa. |
| 3 | [One hot y memoria](03_Representacion_vectorial/03_One_hot_y_memoria.ipynb) | LFM_09_09_2026.ipynb | Ejecutado de principio a fin. |
| 3 | [Analogias con GloVe](03_Representacion_vectorial/04_Analogias_con_GloVe.ipynb) | LFMC_28_09_2026ipynb | Salidas de clase. Falta repetir la ejecución completa. |
| 3 | [Sinonimos TFIDF LSA y spaCy](03_Representacion_vectorial/05_Sinonimos_TFIDF_LSA_y_spaCy.ipynb) | Tareap1_LFMC.ipynb | Salidas de clase. Falta repetir la ejecución completa. |
| 4 | [VADER y Naive Bayes](04_Clasificacion_y_sentimiento/01_VADER_y_Naive_Bayes.ipynb) | Untitled5.ipynb | Salidas de clase. TF relativa corregida; falta repetir el cálculo. |
| 4 | [Clasificar lugares con Naive Bayes](04_Clasificacion_y_sentimiento/02_Clasificar_lugares_con_Naive_Bayes.ipynb) | Untitled7.ipynb | Ejecutado de principio a fin. |
| 5 | [LSA en dos y tres dimensiones](05_SVD_y_LSA/01_LSA_en_dos_y_tres_dimensiones.ipynb) | 5_10_2026_LFMC.ipynb | Ejecutado de principio a fin. |
| 5 | [Error de reconstruccion en corpus](05_SVD_y_LSA/02_Error_de_reconstruccion_en_corpus.ipynb) | Clase_19_10_26_LFMC.ipynb | Ejecutado con los dos textos adjuntos. Cuatro tablas y cinco gráficas verificadas. |
| 5 | [Componentes de mensajes SMS](05_SVD_y_LSA/03_Componentes_de_mensajes_SMS.ipynb) | Untitled6.ipynb | PCA con salidas de clase. Proyección SVD corregida, pendiente de ejecutar. |
| 5 | [Temas en 24 documentos](05_SVD_y_LSA/04_Temas_en_24_documentos.ipynb) | LFMC_Parcial2_Tarea2ipynb | Ejecutado de principio a fin. Matriz TF-IDF de 24 × 175. |
| 6 | [Perceptron XOR y AND](06_Redes_neuronales/01_Perceptron_XOR_y_AND.ipynb) | LFMC_21_09_2026.ipynb | Ejecutado de principio a fin. |
| 6 | [Comparacion CNN RNN en texto](06_Redes_neuronales/02_Comparacion_CNN_RNN_en_texto.ipynb) | Complemento del portafolio | Ejecutado de principio a fin. |
| 6 | [CNN 1D y sentimiento en IMDb](06_Redes_neuronales/03_CNN_1D_sentimiento_IMDb.ipynb) | 11_11_2026.ipynb | Se conservan las cinco épocas de entrenamiento y las dos predicciones de clase. | 
| 7 | [Generacion de calaveritas](07_Generacion_con_Qwen/01_Generacion_de_calaveritas.ipynb) | Parcial_3.ipynb | Salidas de clase. Falta repetir la ejecución completa. |
| 7 | [Muestreo temperatura y prompts](07_Generacion_con_Qwen/02_Muestreo_temperatura_y_prompts.ipynb) | Laboratorio_Qwen_Calaverita.ipynb | Informe corregido y verificado con los 12 poemas originales. Falta repetir la generación con GPU. |

Se encontraron tres cuadernos vacíos y una segunda versión del laboratorio de Qwen sin salidas. El índice conserva la versión de Qwen con los poemas. La comparación complementaria de CNN/RNN se distingue de las 17 actividades de clase recuperadas.

## Referencias y autoría

### Referencias generales

| Tema | Recurso de consulta |
|---|---|
| Fundamentos y preprocesamiento | [NLTK Book](https://www.nltk.org/book/), [documentación de spaCy](https://spacy.io/usage) |
| Representación vectorial, clasificación y reducción dimensional | [Guía de usuario de scikit-learn](https://scikit-learn.org/stable/user_guide.html) |
| Representaciones densas | [GloVe, Stanford NLP](https://nlp.stanford.edu/projects/glove/), [documentación de Gensim](https://radimrehurek.com/gensim/) |
| Redes neuronales | [Documentación de Keras](https://keras.io/), [guías de TensorFlow](https://www.tensorflow.org/guide) |
| Generación de texto | [Documentación de Transformers](https://huggingface.co/docs/transformers/), [Qwen](https://github.com/QwenLM) |

### Procedencia y créditos

Los README de cada módulo incluyen las lecturas correspondientes. La [procedencia de los corpus, modelos y datos](recursos/README.md) identifica los recursos externos. Los cuadernos provienen del material de clase aportado por el estudiante, salvo el complemento marcado en el índice. Las notas de ampliación, las fichas gráficas, la edición técnica y ese complemento se prepararon con asistencia de IA. Las ampliaciones y fichas de esta versión sirven como material de estudio para que el estudiante elabore la teoría, los comentarios analíticos y las infografías de autoría propia que exige la guía.
