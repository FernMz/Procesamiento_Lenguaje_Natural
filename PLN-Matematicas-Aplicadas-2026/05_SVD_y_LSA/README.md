# SVD, PCA y análisis semántico latente

**Portafolio:** Luis Fernando Manzanares Catalán  
Universidad Panamericana · Licenciatura en Matemáticas Aplicadas · 5.º semestre  
Procesamiento de Lenguaje Natural, 2026

[Volver al índice](../README.md)

## Cuadernos

- [LSA en dos y tres dimensiones](01_LSA_en_dos_y_tres_dimensiones.ipynb): matrices, pesos de términos y visualización 2D/3D.
- [Error de reconstrucción en corpus](02_Error_de_reconstruccion_en_corpus.ipynb): comparación de rangos y filtrado de palabras vacías.
- [Componentes de mensajes SMS](03_Componentes_de_mensajes_SMS.ipynb): TF-IDF, PCA y SVD sin centrar.
- [Temas en 24 documentos](04_Temas_en_24_documentos.ipynb): extracción de términos representativos y comparación de proyecciones.

## Infografía

![SVD, LSA y PCA: proyección y error de reconstrucción](infografia.png)

La matriz y la curva de error corresponden al primer corpus del cuaderno 01; el diagrama de puntos es esquemático.

## Fundamento matemático

### 1. De documentos a matrices

Si un corpus contiene $m$ documentos y su vocabulario contiene $n$ términos, se representa mediante $X\in\mathbb R^{m\times n}$. La entrada $x_{ij}$ puede ser un conteo o un peso TF-IDF del término $j$ en el documento $i$. Esta convención se usa en scikit-learn: las filas son documentos. Con frecuencia los vectores viven en espacios de gran dimensión y presentan muchas coordenadas nulas. Reducir la dimensión permite estudiar estructuras comunes, visualizar textos y construir representaciones más compactas.

### 2. Descomposición en valores singulares

Sea $p=\min(m,n)$. La SVD reducida de una matriz real es

$$
X=U\Sigma V^\top,\qquad U\in\mathbb R^{m\times p},\quad \Sigma\in\mathbb R^{p\times p},\quad V\in\mathbb R^{n\times p},
$$

con columnas ortonormales en $U,V$ y valores singulares $\sigma_1\ge\cdots\ge\sigma_p\ge0$ en la diagonal de $\Sigma$. De $Xv_i=\sigma_i u_i$ se obtiene $X^\top Xv_i=\sigma_i^2v_i$. Así, las direcciones derechas pueden interpretarse como autovectores de la matriz simétrica $X^\top X$; sus autovalores son no negativos porque $z^\top X^\top Xz=\|Xz\|_2^2$.

La aproximación de rango a lo sumo $k$ conserva los primeros $k$ términos:

$$
X_k=\sum_{i=1}^k\sigma_i u_i v_i^\top=U_k\Sigma_kV_k^\top.
$$

La representación de los documentos es $Z_k=XV_k=U_k\Sigma_k$. Cada fila contiene las coordenadas de un documento en el subespacio generado por $v_1,\ldots,v_k$. En `TruncatedSVD`, `components_` contiene las filas de $V_k^\top$, `singular_values_` contiene los valores singulares estimados y `fit_transform(X)` calcula las coordenadas. La implementación aleatoria aproxima la SVD exacta.

### 3. Teorema de Eckart–Young y norma de Frobenius

Se define $\|A\|_F^2=\sum_{i,j}|a_{ij}|^2=\operatorname{tr}(A^\top A)$. Para $0\le k\le p$, el teorema de Eckart–Young establece que

$$
\min_{\operatorname{rank}(B)\le k}\|X-B\|_F=\|X-X_k\|_F=\sqrt{\sum_{i=k+1}^p\sigma_i^2}.
$$

El teorema garantiza la optimalidad. Para justificar la fórmula del residuo, observamos que las matrices $u_iv_i^\top$ son ortonormales respecto del producto interno de Frobenius, pues

$$
\langle u_iv_i^\top,u_jv_j^\top\rangle_F=(u_i^\top u_j)(v_i^\top v_j)=\delta_{ij}.
$$

Al desarrollar el cuadrado de la norma del residuo, los productos cruzados desaparecen. En consecuencia, $\|X-X_k\|_F^2=\sum_{i>k}\sigma_i^2$. Esta cantidad decrece al aumentar $k$ y es cero si $k\ge\operatorname{rank}(X)$.

Para $X\ne0$, el error relativo porcentual y la energía retenida son

$$
E_k=100\frac{\|X-X_k\|_F}{\|X\|_F},\qquad R_k=100\frac{\sum_{i\le k}\sigma_i^2}{\sum_{i\le p}\sigma_i^2}.
$$

Por tanto, $R_k=100(1-(E_k/100)^2)$. No son porcentajes complementarios directos. Por ejemplo, con valores singulares 4 y 3, retener uno produce un error de 60 % y conserva 64 % de la energía.

### 4. LSA y PCA

LSA suele aplicar SVD truncada a la matriz de texto sin centrar; la coocurrencia permite relacionar términos que aparecen en contextos comunes. Los pesos de una componente pueden tener signos opuestos. Cambiar simultáneamente el signo de un par de vectores singulares no cambia la reconstrucción. Nombrar un tema exige interpretar los términos y los documentos asociados; no existe garantía de que las direcciones sean clases semánticas.

PCA parte de $X_c=X-\mathbf 1\mu^\top$, con $\mu$ el vector de medias de las columnas. Las direcciones principales son los autovectores de la covarianza $X_c^\top X_c/(m-1)$, si $m>1$. Para reconstruir se añade de nuevo la media, así que su aproximación es afín. Con dos componentes puede obtener una matriz reconstruida de rango tres, a diferencia de una aproximación lineal de rango dos.

**Aplicaciones:** búsqueda semántica, exploración de corpus, reducción de características antes de un clasificador y visualización 2D/3D. **Limitaciones:** pérdida de detalle al truncar, sensibilidad al vocabulario y corpus, dificultad para interpretar componentes y coste de convertir matrices dispersas grandes en densas. Un error pequeño no garantiza preservar la negación, la intención o la relevancia para una tarea.

## Experimentos de ampliación (asistidos)

### Elección del rango en la matriz de cinco documentos

Se usa la SVD exacta de la matriz de clase del cuaderno 01 y se verifica la identidad de Frobenius para todos los rangos.

| Rango k | Error relativo (%) | Energía retenida (%) |
|---:|---:|---:|
| 0 | 100.00 | 0.00 |
| 1 | 75.97 | 42.28 |
| 2 | 55.18 | 69.56 |
| 3 | 38.41 | 85.25 |
| 4 | 23.79 | 94.34 |
| 5 | 0.00 | 100.00 |

Retener tres componentes es suficiente para una tolerancia de error de 40 %, pero no para retener el 90 % de la energía. La segunda condición exige cuatro. El objetivo matemático debe fijarse antes de elegir el rango.

### Efecto de eliminar stopwords

Resultados del cuaderno 02 utilizando los archivos originales del repositorio:

| Archivo | Filtro | Documentos | Términos | Rango | k para 90 % de energía |
|---|---|---:|---:|---:|---:|
| texto_1.txt | Sin filtro | 14 | 433 | 14 | 10 |
| texto_1.txt | Con stopwords | 14 | 313 | 14 | 12 |
| texto_2.txt | Sin filtro | 10 | 174 | 7 | 5 |
| texto_2.txt | Con stopwords | 10 | 116 | 7 | 6 |

Aunque disminuye el vocabulario, el rango permanece igual y la energía se distribuye de modo que requiere más componentes para alcanzar el mismo porcentaje. La normalización del error depende de cada matriz; no equivale a medir pérdida semántica sobre un mismo objeto.

### LSA frente a PCA en los 24 documentos

El cuaderno 04 reconstruye la misma matriz TF-IDF con dos componentes. Los errores relativos obtenidos son 93.47 % para LSA (rango 2) y 90.45 % para PCA (rango 3 tras sumar la media). El menor residuo de PCA no contradice Eckart–Young, pues la restricción de rango de ambas reconstrucciones no es la misma. No implica superioridad de PCA para búsqueda semántica.

## Ejecución y reproducibilidad

Desde la raíz del repositorio, instala las dependencias de `requirements.txt` y abre los notebooks con Jupyter, VS Code o Google Colab. Este módulo utiliza NumPy, pandas, Matplotlib, seaborn, scikit-learn y NLTK. Los cuadernos 02 y 04 leen `recursos/datos/texto_1.txt`, `texto_2.txt`, `corpus.txt` y `stopwords_es_spacy.txt` del repositorio original. En Colab debe clonarse el repositorio y abrirse el cuaderno desde su estructura de carpetas.

Para el cuaderno 03 se necesita el [TSV original de SMS](https://raw.githubusercontent.com/justmarkham/pycon-2016-tutorial/master/data/sms.tsv). Puede guardarse como `recursos/datos/sms.tsv` o permitir que el cuaderno lo lea directamente por URL. Se recomienda memoria suficiente para convertir TF-IDF a una matriz densa.

- 01, 02 y 04: ejecutados de principio a fin durante la revisión; 18 celdas de código sin errores.
- 03: se conservaron las salidas de clase, claramente identificadas como históricas. No se pudo descargar el corpus externo en el entorno de revisión; la ejecución nueva completa sigue pendiente.

## Lecturas y créditos

- [scikit-learn: SVD truncada y LSA](https://scikit-learn.org/stable/modules/decomposition.html#truncated-singular-value-decomposition-and-latent-semantic-analysis).
- [scikit-learn: PCA](https://scikit-learn.org/stable/modules/decomposition.html#pca).
- [Eckart y Young: The approximation of one matrix by another of lower rank (1936)](https://doi.org/10.1007/BF02288367).
- [Dataset SMS de la práctica, repositorio de Just Markham](https://github.com/justmarkham/pycon-2016-tutorial/blob/master/data/sms.tsv).
- Corpus y actividades originales: materiales del curso. Lista de stopwords: spaCy, conservada en los recursos del repositorio.

Las ampliaciones matemáticas, reflexiones, experimentos y propuesta de infografía se prepararon con asistencia de IA. Constituyen material de revisión; la redacción y validación personal exigidas por los lineamientos corresponden al estudiante.
