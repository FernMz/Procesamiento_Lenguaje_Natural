# Fundamentos de IA y PLN

**Portafolio de Luis Fernando Manzanares Catalán**  
Universidad Panamericana · Licenciatura en Matemáticas Aplicadas · 5.º semestre · Procesamiento de Lenguaje Natural · 2026

[Volver al índice](../README.md)

## Objetivo y cuaderno de trabajo

Estudiar cómo se puede reconocer una estructura del lenguaje natural mediante reglas formales y cómo se utiliza la información extraída para decidir una respuesta.

- [01. Saludos con expresiones regulares](01_Saludos_con_expresiones_regulares.ipynb): práctica original en inglés, adaptación al español, verificación de casos y comparación experimental.

## Infografía

![Flujo del reconocedor español, ejemplos de aceptación y rechazo, fundamento matemático y limitaciones](infografia.png)

*Propuesta visual asistida por IA; las respuestas de algunas ramas se muestran abreviadas. Véase el notebook para las cadenas completas.*

## Fundamentos matemáticos

### Lenguajes formales y naturales

Sea $\Sigma$ un alfabeto finito. Denotamos por $\Sigma^*$ el conjunto de todas las cadenas finitas formadas con sus símbolos, incluida la cadena vacía $\varepsilon$. Un lenguaje formal es cualquier subconjunto $L\subseteq\Sigma^*$.

La utilidad de esta definición en PLN es que podemos separar el problema de determinar si una cadena cumple una regla del problema de interpretar lo que significa. Por ejemplo, `hola` y `hola bot` son saludos naturales, pero el patrón español de la práctica solo reconoce el segundo porque exige un destinatario.

Una expresión regular clásica describe un lenguaje regular mediante operaciones como la unión, la concatenación y la estrella de Kleene. Si $A$ y $B$ son lenguajes, su concatenación se define por $AB=\{xy:x\in A,\ y\in B\}$ y $A^*=\bigcup_{n\geq 0}A^n$, con $A^0=\{\varepsilon\}$.

La estructura básica de nuestro patrón combina saludos, separadores y nombres. Se añaden condiciones de inicio y fin, espacios iniciales opcionales y coincidencia sin distinción de mayúsculas. El módulo `re` de Python tiene extensiones que van más allá de las expresiones regulares clásicas; esta práctica no necesita esas extensiones.

### Autómatas y máquinas de estados finitos

Un autómata finito determinista es una quíntupla

$$
\mathcal A=(Q,\Sigma,\delta,q_0,F),
$$

donde $Q$ es un conjunto finito de estados, $\Sigma$ es el alfabeto, $\delta:Q\times\Sigma\to Q$ es la función de transición, $q_0\in Q$ es el estado inicial y $F\subseteq Q$ es el conjunto de estados de aceptación.

Extendemos la transición a cadenas mediante $\delta^*(q,\varepsilon)=q$ y $\delta^*(q,xa)=\delta(\delta^*(q,x),a)$, para $a\in\Sigma$. El lenguaje reconocido es

$$
L(\mathcal A)=\{x\in\Sigma^*: \delta^*(q_0,x)\in F\}.
$$

Así, una cadena se acepta cuando, después de leer todos sus símbolos, el autómata termina en un estado de aceptación. Los lenguajes reconocidos por autómatas finitos son precisamente los lenguajes regulares.

En el ejemplo, la secuencia conceptual de reconocimiento es saludo → separador → nombre. No es el autómata completo: harían falta estados adicionales para distinguir letras, alternativas, contar separadores y controlar la longitud del nombre.

### Reconocimiento y decisión por conjuntos

El código español utiliza dos conjuntos disjuntos de destinatarios:

- $A=\{\text{tú, tu, usted}\}$: formas de tratamiento breves.
- $B=\{\text{rosa, bot, asistente, chatterbot}\}$: nombres reconocidos del bot.

Sea $L$ el conjunto de cadenas aceptadas por el patrón de Python y $n(x)$ el nombre capturado y convertido a minúsculas cuando $x\in L$. La lógica de decisión puede expresarse mediante una función de categorías:

$$
f(x)=\begin{cases}
0,&x\notin L,\\
1,&x\in L\text{ y }n(x)\in A,\\
2,&x\in L\text{ y }n(x)\in B,\\
3,&x\in L\text{ y }n(x)\notin A\cup B.
\end{cases}
$$

Las cuatro categorías corresponden, respectivamente, a rechazo, respuesta breve, saludo al usuario y respuesta para un destinatario desconocido. Como $A\cap B=\varnothing$, las dos categorías de pertenencia no se superponen. El patrón identifica la forma de la cadena; la función decide qué hacer con la captura. Esta distinción es importante porque aceptar una cadena no implica comprender su significado.

### Test de Turing y Habitación China

En *Computing Machinery and Intelligence* (1950), Alan Turing propone estudiar el comportamiento observable de una máquina mediante el juego de imitación. En lugar de resolver directamente qué significa pensar, plantea un criterio de interacción mediante preguntas y respuestas.

John Searle, en *Minds, Brains, and Programs* (1980), propone la Habitación China como objeción a la idea de que la ejecución de un programa sea suficiente para comprender un lenguaje. Una persona que manipula símbolos según reglas puede producir respuestas adecuadas sin conocer el significado de los símbolos.

La práctica de saludos permite apreciar la diferencia entre ambos planos: una respuesta puede parecer apropiada y, sin embargo, proceder de una regla de coincidencia y pertenencia a conjuntos. El ejemplo no prueba por sí mismo ninguna conclusión general sobre la posibilidad de inteligencia o comprensión en máquinas.

## Verificación experimental

El cuaderno conserva la tabla original de clase y contrasta sus seis casos, además de dos casos diagnósticos. En particular, `hey ROSA` sí produce respuesta, mientras que `hey U` no lo hace con la lógica original; `greeter_name` está definida como cadena vacía.

La ampliación experimental sugerida compara el patrón español original con una variante que reconoce `qué onda` y admite espacios finales. Se usan 14 entradas seleccionadas y etiquetadas para probar las reglas de un saludo dirigido a un destinatario.

| Patrón | Verdaderos positivos | Verdaderos negativos | Falsos positivos | Falsos negativos | Aciertos |
|---|---:|---:|---:|---:|---:|
| Original | 8 | 3 | 0 | 3 | 11/14 |
| Variante | 10 | 3 | 0 | 1 | 13/14 |

La variante mejora en los dos casos previstos, aunque no acepta cuatro espacios separadores. Los resultados describen exclusivamente este conjunto de pruebas, no la precisión general sobre el lenguaje natural.

## Reflexión analítica (borrador asistido)

La comparación de patrones permite entender que la cobertura sintáctica y la interpretación de una entrada son problemas distintos. Si $L_0$ y $L_1$ son los lenguajes reconocidos por el patrón original y la variante, respectivamente, se tiene $L_0\subsetneq L_1$. Sin embargo, ampliar el conjunto reconocido no garantiza mejorar la clasificación fuera de las pruebas seleccionadas. La modificación recupera dos falsos negativos en la muestra de 14 entradas, pero no resuelve todos los casos posibles.

Como diagnóstico adicional, ambos patrones rechazan `hola Ana María` y `hola 123`. El primer caso muestra una limitación con nombres compuestos; el segundo confirma la restricción alfabética. Permitir un segundo componente del nombre ampliaría la cobertura, aunque también podría aceptar frases que no fueran nombres. Esta observación motiva distinguir entre reconocimiento formal y comprensión de la intención.

Esta reflexión y las pruebas adicionales se ofrecen como material de apoyo asistido; la autoría personal exigida en el apartado 7 sigue pendiente.

## Aplicaciones y limitaciones

Este método es apropiado para reconocer entradas estructuradas, filtrar saludos en interfaces sencillas o extraer campos en textos con formato conocido. Sus ventajas son la transparencia, la ausencia de entrenamiento y el control explícito de las reglas. Sus limitaciones incluyen la cobertura restringida, la dificultad de manejar variantes no previstas y la ausencia de un modelo del contexto o la intención.

## Reproducibilidad

El cuaderno se puede abrir en Jupyter, Google Colab o VS Code con soporte de notebooks y Python 3.9 o posterior. Solo utiliza el módulo estándar `re`; no necesita descargar datos ni instalar dependencias externas. Ejecutar las celdas de arriba hacia abajo. La versión incluida contiene las salidas de una ejecución completa de sus cinco celdas de código.

## Lecturas y créditos

- Material del curso: práctica de saludos en inglés y adaptación al español conservadas en el cuaderno entregado.
- [Python · Regular Expression HOWTO](https://docs.python.org/3/howto/regex.html): sintaxis, grupos y opciones de coincidencia.
- [Python · módulo re](https://docs.python.org/3/library/re.html): diferencias entre `match` y `fullmatch`.
- [Turing, A. M. (1950). Computing Machinery and Intelligence](https://doi.org/10.1093/mind/LIX.236.433).
- [Searle, J. R. (1980). Minds, Brains, and Programs](https://doi.org/10.1017/S0140525X00005756).

Las notas de ampliación, la documentación de los experimentos y la propuesta gráfica se prepararon con asistencia de IA como material de apoyo. La redacción teórica y analítica personal y el diseño visual propio deben elaborarse conforme al apartado 7 de los lineamientos. Al final del cuaderno se incluye una propuesta de reflexión y dos casos de diagnóstico adicionales, identificados como material asistido.
