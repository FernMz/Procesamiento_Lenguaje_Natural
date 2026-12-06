# Generación de texto con Qwen

**Portafolio de:** Luis Fernando Manzanares Catalán  
Universidad Panamericana · Licenciatura en Matemáticas Aplicadas · 5.º semestre  
Procesamiento de Lenguaje Natural · Módulo 07

[Volver al índice](../README.md) · [Generación de calaveritas](01_Generacion_de_calaveritas.ipynb) · [Laboratorio de muestreo](02_Muestreo_temperatura_y_prompts.ipynb)

## Objetivos

Comprender la generación autorregresiva, distinguir la selección voraz del muestreo y estudiar matemáticamente el efecto de la temperatura y de `top_p`. Aplicar estos conceptos al diseño de prompts para generar calaveritas literarias, evaluar el cumplimiento de restricciones y reconocer los límites de un modelo generativo.

## Cuadernos

- [Generación de calaveritas](01_Generacion_de_calaveritas.ipynb): mensajes de sistema y usuario, parámetros de generación y evaluación de dos poemas.
- [Muestreo, temperatura y prompts](02_Muestreo_temperatura_y_prompts.ipynb): clasificación del contexto mediante Naive Bayes, comparación controlada de parámetros, evaluación de forma y palabras clave, entropía y muestreo por núcleo.

## Infografía

![Generación autorregresiva, temperatura y evaluación de prompts](infografia.png)

## Fundamentos matemáticos

### Generación autorregresiva

Sea $x$ el prompt y $y=(y_1,\ldots,y_n)$ una secuencia de tokens de salida. Por la regla de la cadena de la probabilidad,

$$P(y\mid x)=\prod_{t=1}^n P(y_t\mid x,y_1,\ldots,y_{t-1}).$$

El modelo estima una distribución para cada posición a partir del contexto disponible. Un token es una unidad del vocabulario del modelo y no necesariamente una palabra o una sílaba. Los mensajes `system` y `user` pasan a formar parte del contexto; no constituyen un mecanismo formal que garantice las restricciones literarias.

### Softmax y temperatura

Dado un vocabulario finito de tamaño $V$, sea $z_i$ el logit del token $i$. Para $T>0$, la distribución antes de aplicar filtros es

$$p_i(T)=\frac{e^{z_i/T}}{\sum_{j=1}^V e^{z_j/T}}.$$

Como las exponenciales son positivas y el denominador es su suma, $p_i>0$ y $\sum_i p_i=1$. Si $z_i>z_j$, entonces

$$\frac{p_i(T)}{p_j(T)}=e^{(z_i-z_j)/T}.$$

Esta razón disminuye cuando aumenta $T$. La temperatura modifica la concentración de las probabilidades, no el orden de los logits. En el límite $T\to\infty$, la distribución converge a la uniforme; cuando $T\to0^+$, concentra su masa uniformemente entre los tokens que alcanzan el máximo. Con decodificación voraz se elige un máximo en cada paso; no es necesario efectuar el muestreo.

### Aportación matemática: entropía y temperatura

La entropía de Shannon mide la incertidumbre de una distribución discreta:

$$H(T)=-\sum_i p_i(T)\log p_i(T).$$

Para logits fijos, definimos $Z(T)=\sum_i e^{z_i/T}$ y $\mu(T)=\sum_i p_i(T)z_i$. Al sustituir $\log p_i=z_i/T-\log Z$, obtenemos $H=\log Z-\mu/T$. Además,

$$\frac{d p_i}{dT}=-\frac{p_i(z_i-\mu)}{T^2},\qquad \frac{d\mu}{dT}=-\frac{\sum_i p_i z_i^2-\mu^2}{T^2}.$$

Como $(\log Z)'=-\mu/T^2$, al derivar la expresión de la entropía se cancelan los términos que contienen $\mu$:

$$\frac{dH}{dT}=\frac{\operatorname{Var}_{p(T)}(z)}{T^3}\geq0.$$

La desigualdad es estricta cuando los logits no son todos iguales. Esto demuestra que, para un mismo conjunto de logits antes de filtros, aumentar la temperatura incrementa la incertidumbre. No demuestra que un poema completo sea más creativo, menos coherente o tenga mayor entropía en todos sus pasos: el contexto y los logits pueden cambiar según los tokens seleccionados.

### Muestreo por núcleo y longitud

Ordenemos las probabilidades de mayor a menor. Para un umbral $q\in(0,1]$, se conserva el prefijo mínimo de tamaño $k$ tal que $\sum_{i=1}^k p_{(i)}\geq q$ y se renormaliza la masa retenida. Así, `top_p` determina el conjunto candidato, mientras la temperatura modifica sus probabilidades antes de truncar. `max_new_tokens` fija un límite de tokens nuevos; no controla directamente versos, estrofas ni sílabas.

## Experimentación y análisis de resultados

### Generación de calaveritas

Las dos salidas históricas del primer notebook contienen dos estrofas de cuatro versos, pero no cumplen todas las instrucciones. El poema de Luis contiene «mano» y «tarde», que no riman en consonante. El de Leonardo interpreta al personaje como un gato y no menciona literalmente a la Catrina. La estructura formal no garantiza fidelidad semántica ni calidad literaria.

### Comparación controlada de parámetros

En la práctica de Carlos se mantiene el lugar oficina. A1 y A2 producen exactamente el mismo texto con selección voraz; B1 y B2 difieren al cambiar la semilla. Al pasar de T=0.4 a T=1.2 con el mismo prompt y semilla, la salida pasa de 8 a 17 versos e introduce elementos inconexos como la jirafa. Reducir `top_p` a 0.45 conserva ocho versos en ese ensayo, pero no garantiza rima. El límite de 35 tokens corta la salida de E1, que es prefijo de E2.

El experimento factorial mantiene `top_p=0.9`, semilla 11 y máximo de 180 tokens. Se comparan las salidas históricas:

| Prompt | Temperatura | Estrofas | Versos | Claves (subcadena) | Claves (exactas) |
|---|---:|---:|---:|---:|---:|
| Básico | 0.4 | 2 | 8 | 5/7 | 5/7 |
| Guiado | 0.4 | 2 | 8 | 6/7 | 6/7 |
| Básico | 1.2 | 5 | 17 | 4/7 | 3/7 |
| Guiado | 1.2 | 3 | 10 | 6/7 | 6/7 |

El conteo original admite subcadenas: «junta» cuenta dentro de «juntas». La variante estricta evita esta coincidencia y permite identificar la palabra omitida. Ambos prompts guiados omiten «computadora». El guiado a T=0.4 ofrece el mejor balance observado entre estructura y conservación de palabras, aunque su remate sobre el jefe es ambiguo. La comparación no constituye evidencia estadística general: se generó un poema por combinación, con un solo personaje y una sola semilla en el experimento factorial.

### Aportación experimental: entropía y candidatos

Se mantienen los logits $(2,1,0)$, se varían la temperatura y el umbral de núcleo, y se comprueba la hipótesis de que el aumento de temperatura incrementa la entropía y puede ampliar el núcleo. El segundo notebook ejecuta el cálculo de softmax con estabilidad numérica, comprueba que las probabilidades suman uno y grafica la entropía.

| T | Token A | Token B | Token C | Entropía (nats) | Candidatos para `top_p=0.9` |
|---:|---:|---:|---:|---:|---:|
| 0.4 | 0.918423 | 0.075389 | 0.006188 | 0.304511 | 1 |
| 1.2 | 0.615963 | 0.267696 | 0.116340 | 0.901549 | 3 |

A T=0.4 el token A basta para acumular 0.9 de probabilidad; a T=1.2 los dos primeros acumulan solo 0.883660, por lo que se necesita el tercero. Con `top_p=0.45`, basta el primero en ambas temperaturas. El resultado conecta las dos decisiones de decodificación con una misma distribución probabilística. Los logits son didácticos, no extraídos de Qwen.

### Aplicaciones y limitaciones

Para generar contenido sujeto a restricciones conviene combinar un modelo probabilístico con verificadores deterministas. Se pueden rechazar salidas que no contengan dos estrofas de cuatro versos o que omitan palabras obligatorias. En cambio, la rima consonante, el cómputo silábico, el humor y la coherencia narrativa requieren criterios adicionales. El uso de semillas y parámetros fijos facilita la comparación, pero no garantiza igualdad exacta entre distintas versiones de bibliotecas, modelos o hardware.

## Reproducción

En un entorno Python con Jupyter o VS Code:

```bash
python -m pip install numpy matplotlib scikit-learn jupyter
```

Los dos notebooks se ejecutaron de principio a fin en modo histórico, sin errores, en un entorno sin GPU. En ese modo se leen los poemas conservados en las salidas originales, se recalcula la clasificación, se verifican las métricas y se ejecuta el experimento matemático. No se ejecutó nuevamente Qwen.

Para generar nuevas salidas en Google Colab, seleccionar **Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU**, instalar las dependencias en una celda:

```python
%pip install "transformers>=4.37" accelerate torch numpy matplotlib scikit-learn
```

Reiniciar la sesión si se solicita, cambiar `EJECUTAR_QWEN = True` y ejecutar todas las celdas. Se necesita acceso a Hugging Face y memoria suficiente para descargar y cargar Qwen2.5-3B-Instruct. No se requiere un archivo de datos externo para el corpus de lugares, pues está incluido en el notebook. El segundo cuaderno exporta un reporte Markdown con la procedencia de las salidas.

## Lecturas y créditos

- [Qwen · Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct): ficha del modelo y requisitos.
- [Hugging Face · Generation strategies](https://huggingface.co/docs/transformers/generation_strategies): estrategias y parámetros de decodificación.
- [Holtzman et al. · The Curious Case of Neural Text Degeneration](https://arxiv.org/abs/1904.09751): muestreo por núcleo.
- [scikit-learn · Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html): fundamento del clasificador de lugares.
- Material original: prácticas de clase y laboratorio de Qwen, con sus salidas guardadas. La referencia de Carlos es el texto de trabajo incluido en el cuaderno, no un manuscrito certificado del estudiante.
- Las ampliaciones teóricas, comentarios analíticos, experimentos complementarios y propuesta visual fueron elaborados con asistencia de IA; no se certifican como autoría personal del estudiante.
