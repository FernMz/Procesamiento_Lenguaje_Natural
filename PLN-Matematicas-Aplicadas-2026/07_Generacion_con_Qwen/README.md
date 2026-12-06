# Generación de texto con Qwen

[Volver al índice](../README.md)

## Cuadernos

- [Generacion de calaveritas](01_Generacion_de_calaveritas.ipynb)
- [Muestreo temperatura y prompts](02_Muestreo_temperatura_y_prompts.ipynb)

## Notas de estudio

A partir de puntajes $z_i$, el muestreo con temperatura $T>0$ usa $p_i=\exp(z_i/T)/\sum_j\exp(z_j/T)$. Si $z_1>z_2$ entonces $p_1/p_2=\exp((z_1-z_2)/T)$: al subir $T$, la ventaja relativa del token más probable disminuye.

En muestreo por núcleo, top_p conserva candidatos de mayor probabilidad hasta acumular el umbral y renormaliza sus pesos. El modo voraz elige el máximo en cada paso. Conservar semilla, modelo y prompt permite examinar un cambio de parámetro con mayor control.

El laboratorio cuenta versos no vacíos, estrofas y palabras clave en cada poema. Esos conteos comprueban una parte de la consigna. La rima consonante, la métrica y la coherencia requieren además lectura del texto generado.

## Infografía

![Resumen visual de Generación de texto con Qwen](infografia.png)

## Lecturas y créditos

- [Qwen · Ficha del modelo Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct)
- [Transformers · Estrategias de generación](https://huggingface.co/docs/transformers/generation_strategies)
