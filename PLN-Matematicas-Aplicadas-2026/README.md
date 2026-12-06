# Portafolio de Procesamiento de Lenguaje Natural

**Luis Fernando Manzanares Catalán** · Licenciatura en Matemáticas Aplicadas · Universidad Panamericana · 5.º semestre, 2026.

El portafolio reúne prácticas sobre reconocimiento por reglas, preparación de texto, representación vectorial, clasificación y modelos neuronales. El recorrido conecta el código con tres preguntas matemáticas: qué información conserva una representación, cómo se mide la semejanza y qué conclusiones permite un experimento.

## Índice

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

En GitHub, copia la URL HTTPS del repositorio desde **Code**. En estos comandos, sustituye `URL_HTTPS` por esa dirección.

```bash
git clone URL_HTTPS PLN-Matematicas-Aplicadas-2026
cd PLN-Matematicas-Aplicadas-2026
python -m venv .venv
```

Activa el entorno con `source .venv/bin/activate` en macOS/Linux o `.venv\Scripts\Activate.ps1` en PowerShell. Se sugiere Python 3.11. Instala las dependencias y los recursos lingüísticos antes de abrir JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m nltk.downloader punkt punkt_tab stopwords movie_reviews
python -m spacy download en_core_web_sm
python -m spacy download es_core_news_md
python -m jupyterlab
```

En VS Code, selecciona el kernel de ese entorno, abre un cuaderno y ejecuta todas las celdas en orden. Los datos locales se leen desde `recursos/datos/`. La primera descarga de GloVe o Qwen requiere conexión a Internet y espacio para los pesos. El laboratorio de Qwen exige GPU con CUDA.

En Colab, usa un entorno con GPU para Qwen. Clona el repositorio en `/content`, instala las dependencias del cuaderno y entra en la carpeta clonada con `%cd /content/PLN-Matematicas-Aplicadas-2026` antes de los bloques que leen datos locales. Abrir un cuaderno individual en Colab no copia los corpus.

## Inventario y verificación

La tabla identifica qué ejecuciones se repitieron durante la preparación. Las salidas de clase se conservan como registro de la ejecución original. Las celdas corregidas que requieren una ejecución nueva se señalan por separado.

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

Los README de cada módulo incluyen las lecturas correspondientes. La [procedencia de los corpus, modelos y datos](recursos/README.md) identifica los recursos externos. Los cuadernos provienen del material de clase aportado por el estudiante, salvo el complemento marcado en el índice. Las notas de ampliación, las fichas gráficas, la edición técnica y ese complemento se prepararon con asistencia de IA. Las ampliaciones y fichas de esta versión sirven como material de estudio para que el estudiante elabore la teoría, los comentarios analíticos y las infografías de autoría propia que exige la guía.
