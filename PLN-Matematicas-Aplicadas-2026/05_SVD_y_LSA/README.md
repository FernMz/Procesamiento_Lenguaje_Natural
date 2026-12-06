# SVD, PCA y análisis semántico latente

[Volver al índice](../README.md)

## Cuadernos

- [LSA en dos y tres dimensiones](01_LSA_en_dos_y_tres_dimensiones.ipynb)
- [Error de reconstruccion en corpus](02_Error_de_reconstruccion_en_corpus.ipynb)
- [Componentes de mensajes SMS](03_Componentes_de_mensajes_SMS.ipynb)
- [Temas en 24 documentos](04_Temas_en_24_documentos.ipynb)

## Notas de estudio

Para una matriz documento–término $X=U\Sigma V^\top$, las filas de $U_k\Sigma_k=XV_k$ son coordenadas documentales y las filas de $V_k^\top$ contienen pesos de términos. Cambiar simultáneamente el signo de un par de vectores singulares deja igual el producto.

El teorema de Eckart–Young da una mejor aproximación de rango a lo sumo $k$ en norma de Frobenius, donde $\|A\|_F^2=\sum_{ij}|a_{ij}|^2$. El residuo exacto cumple

$$
\|X-X_k\|_F^2=\sum_{j>k}\sigma_j^2.
$$

Por ejemplo, con valores singulares 4 y 3, conservar uno produce error relativo $3/\sqrt{16+9}=0.6$. Para expresarlo como porcentaje se multiplica por 100.

LSA suele trabajar con la matriz de texto sin centrar. PCA centra las columnas antes de proyectar. El nombre de un «tema» requiere interpretar conjuntamente varios términos y documentos.

## Infografía

![Resumen visual de SVD, PCA y análisis semántico latente](infografia.png)

## Lecturas y créditos

- [scikit-learn · SVD truncada y LSA](https://scikit-learn.org/stable/modules/decomposition.html#truncated-singular-value-decomposition-and-latent-semantic-analysis)
- [Eckart y Young · Aproximación de matrices](https://doi.org/10.1007/BF02288367)
