# Preprocesamiento y morfología

**Portafolio de:** Luis Fernando Manzanares Catalán  
Universidad Panamericana · Licenciatura en Matemáticas Aplicadas · 5.º semestre  
Procesamiento de Lenguaje Natural · Módulo 02

[Volver al índice](../README.md) · [Abrir notebook](01_Tokenizacion_y_etiquetas_POS.ipynb)

## Objetivos

Distinguir las unidades que utiliza el PLN, identificar categorías gramaticales y estudiar cómo las transformaciones de normalización cambian la representación del texto. La actividad original utiliza un fragmento de *Sherlock Holmes*, segmentado con NLTK y etiquetado con spaCy.

## Cuaderno

- [Tokenización y etiquetas POS](01_Tokenizacion_y_etiquetas_POS.ipynb): práctica de clase, fundamentos, experimentos y análisis de resultados.

## Infografía

![Segmentación, tokenización, POS y normalización](infografia.png)

## Fundamentos matemáticos

### Segmentación y tokenización

Un documento es una cadena $x\in\Sigma^*$, donde $\Sigma$ es el alfabeto. La tokenización produce una secuencia ordenada $\tau(x)=(t_1,\ldots,t_n)$; las repeticiones y la posición importan. El vocabulario asociado es $V=\{t_i:1\leq i\leq n\}$, un conjunto de tipos distintos. En el fragmento original se obtienen tres oraciones y 34 tokens, incluida la puntuación. En la segunda oración, `have` recibe la etiqueta AUX, `seldom` ADV y `heard` VERB, según la salida guardada de clase.

### Normalización y relaciones de equivalencia

Sea $T:X\to Y$ una transformación determinista sobre formas textuales. Definimos

$$x\sim y\iff T(x)=T(y).$$

La relación es reflexiva, simétrica y transitiva por las propiedades de la igualdad. Las clases $[x]=\{y\in X:T(y)=T(x)\}$ forman una partición de $X$. La función $[x]\mapsto T(x)$ está bien definida y es biyectiva entre el conjunto cociente $X/\sim$ y la imagen $T(X)$. Por tanto, para un vocabulario finito $V\subseteq X$,

$$|T(V)|\leq |V|.$$

La igualdad se cumple si y solo si la restricción de $T$ a $V$ es inyectiva. Convertir a minúsculas agrupa variantes como «Hola» y «hola», pero también puede confundir «Rosa» (nombre propio) con «rosa» (flor). Reducir el vocabulario no es necesariamente conservar el significado.

### Morfología y etiquetado POS

El *stemming* reduce palabras mediante reglas de afijos; su salida no necesariamente es una palabra válida. El lematizador busca formas de diccionario, a menudo utilizando información contextual. El etiquetado POS asigna categorías como sustantivo (NOUN), verbo (VERB), pronombre (PRON) y adverbio (ADV). No debe confundirse con la tokenización. Por ejemplo, en «ella vino» el contexto ayuda a interpretar *vino* como forma de *venir*, mientras que en «el vino» es sustantivo.

### Palabras vacías y pérdida de información

Eliminar palabras frecuentes puede reducir ruido y dimensiones, pero debe adaptarse a la tarea. Eliminar «no» en análisis de sentimiento puede hacer que dos reseñas de polaridad distinta tengan la misma representación. En búsqueda documental, normalizar puede facilitar coincidencias; en extracción de entidades, las mayúsculas pueden aportar información relevante.

## Variación experimental y análisis (borrador asistido)

El notebook contiene un vocabulario controlado de siete formas. La normalización a minúsculas produce tres clases distintas: `hola`, `rosa` y `adiós`. La reducción observada es $100(1-3/7)\approx57.14\%$. El resultado confirma la desigualdad anterior para este conjunto concreto; no mide el rendimiento de un clasificador.

Además, con una lista de stopwords didáctica, «me gusta la película» y «no me gusta la película» se transforman ambas en `['gusta', 'película']` al eliminar la negación. Si un clasificador solo recibe esas secuencias, no puede asignarles salidas distintas de manera determinista. Conservar «no» evita esa colisión específica. El notebook también compara formas obtenidas mediante Snowball stemming y prepara un ejemplo de lematización con spaCy.

**Aportación personal pendiente:** seleccionar ejemplos nuevos, decidir qué distinciones deben conservarse para una aplicación concreta y explicar los resultados. Las ampliaciones y la propuesta visual se elaboraron con asistencia de IA; no se certifican como autoría personal del estudiante.

## Reproducción

En una terminal del entorno Python, instalar las dependencias y los recursos:

```bash
python -m pip install nltk spacy
python -m nltk.downloader punkt punkt_tab stopwords
python -m spacy download en_core_web_sm
```

En Google Colab, ejecutar los mismos comandos en celdas con `!` al inicio (o instalar paquetes mediante `%pip`), reiniciar el kernel si es necesario y ejecutar todas las celdas. En VS Code, seleccionar el entorno instalado como kernel del notebook.

La revisión local ejecutó las seis celdas de código con NLTK 3.9.2 y spaCy 3.8.11, sin excepciones. Sin embargo, el entorno no pudo descargar `punkt_tab` ni `en_core_web_sm` debido a falta de acceso de red. Se utilizó Punkt sin entrenamiento y un tokenizador inglés sin modelo; el etiquetado POS y la lematización del modelo entrenado quedan pendientes de nueva ejecución. Se conserva explícitamente la salida original de clase. Los experimentos de normalización, stemming y filtrado sí se ejecutaron localmente.

## Lecturas y créditos

- [Bird, Klein y Loper · Processing Raw Text](https://www.nltk.org/book/ch03.html)
- [spaCy · Linguistic Features](https://spacy.io/usage/linguistic-features)
- [spaCy · Models and Languages](https://spacy.io/usage/models)
- Arthur Conan Doyle, *A Scandal in Bohemia*: fragmento utilizado en la actividad de clase.
- Material de clase: notebook original de tokenización y etiquetas POS. Ampliaciones, experimento de ejemplo e infografía: propuestas asistidas por IA.
