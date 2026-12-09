---
title: "2.3 - ¿Qué es un modelo de IA? Entrenamiento e inferencia"
description: "Un modelo es una máquina con ruedas. Entrenar es girarlas con ejemplos de respuesta conocida; inferir es usar las ruedas ya fijas para responder preguntas nuevas."
weight: 31
draft: false
slug: "que-es-un-modelo-de-ia"
---

## Una máquina con ruedas

Todo el mundo habla de *entrenar* y de *usar* modelos de inteligencia artificial. Pero ¿qué es, exactamente, un modelo?

Piensa en una máquina: por un lado entra un dato, por el otro sale una respuesta, y en medio hay unas cuantas **ruedas** que deciden cómo se pasa de uno a otra. Esas ruedas son los **parámetros** del modelo. En la regresión lineal, el modelo más sencillo que existe, solo hay dos: la **inclinación** y la **altura de partida** de una recta. Un gran modelo de lenguaje funciona igual, solo que con miles de millones de ruedas en lugar de dos.

Tomemos el problema que tiene Minermont en el libro: ¿cuántas mascarillas va a necesitar mañana el hospital? El dato de entrada es el número de pacientes, la respuesta es el número de mascarillas, y la recta que hay en medio es el modelo.

{{< youtube-video url="https://www.youtube.com/watch?v=GTo1VwOe2Xc" id="GTo1VwOe2Xc" alt="¿Qué es un modelo de IA? Entrenamiento vs. inferencia, explicado fácil" caption="AIA Básicos · Capítulo 2 — ¿Qué es un modelo de IA? Las dos fases de todo modelo, con una sola recta." >}}

## Las dos fases de todo modelo

La sección 2.3 del libro (*Las dos caras del aprendizaje automático: entrenamiento e inferencia*) describe los dos momentos de la vida de cualquier sistema de aprendizaje automático.

### Fase 1 — Entrenamiento: aprender las ruedas

Al modelo se le muestran **ejemplos cuya respuesta ya conocemos**: en el vídeo, 50 días de registros (sintéticos) del hospital, cada uno con los pacientes que llegaron y las mascarillas que se gastaron. En cada ejemplo medimos cuánto se aleja la respuesta del modelo de la real —el **error**— y giramos un poco las ruedas en la dirección que lo reduce. Repetimos hasta que deja de mejorar.

Es un proceso iterativo, puede ser costoso y se hace *antes* de poner el modelo a trabajar. En el libro se hace con el **descenso del gradiente**, que es justamente lo que dice hacia dónde girar cada rueda. Para las mascarillas, la recta entrenada queda en unas **0,78 mascarillas por paciente más 27**, y su fallo típico es de unas **9 mascarillas**.

### Fase 2 — Inferencia: usar las ruedas fijas

Una vez entrenado, las ruedas quedan **bloqueadas**. Ahora le damos al modelo **datos nuevos cuya respuesta no sabemos** —120 pacientes mañana— y simplemente calcula el resultado: unas **120 mascarillas**. Aquí no se aprende nada ni hacen falta respuestas correctas; es rápido y barato, un único cálculo.

La predicción sigue siendo una **estimación**: viene con el error típico que medimos durante el entrenamiento.

| | Entrenamiento | Inferencia |
|---|---|---|
| Para qué | Aprender los parámetros a partir de ejemplos | Aplicarlos a casos nuevos |
| Datos | Ejemplos pasados **con** respuesta conocida | Datos nuevos **sin** respuesta |
| Qué ocurre | Medir el error, ajustar las ruedas, repetir | Un cálculo directo |
| Coste | Intensivo (muchas iteraciones) | Ligero (una sola pasada) |
| Resultado | Un modelo con los parámetros ajustados | Una predicción o una decisión |

Las dos fases no están aisladas: las predicciones que se hacen en la inferencia, una vez contrastadas con lo que pasó de verdad, se convierten en ejemplos nuevos para el siguiente entrenamiento.

## Infografía para imprimir

Todo el vídeo en dos páginas A4: el problema, la máquina con sus dos ruedas, las dos fases y un repaso con cinco ideas que no cabían en el vídeo, las palabras clave y los capítulos. Pensada para clase, para repasar o para colgar en la pared.

{{< infographic slug="ch02-que-es-un-modelo-de-ia" pages="2" title="Infografía: ¿Qué es un modelo de IA?" >}}

{{% notice style="info" title="En el libro" %}}
Esta página acompaña a la **sección 2.3** de *Cerebros Artificiales: Cómo aprenden las máquinas a pensar*, donde unas notas de la AIA explican el ciclo de entrenamiento e inferencia con el ejemplo de los suministros del hospital.
{{% /notice %}}

## Para seguir

- **[📝 Pseudocódigo de la regresión lineal]({{% relref "/how-machines-think/Chapter 2/code/pseudocode-linear-regression.es.md" %}})**: la fase de entrenamiento escrita como algoritmo.
- **[2.1 - Juego de Regresión Lineal]({{% relref "/how-machines-think/Chapter 2/linear-regression/linear_regresion_game.es.md" %}})**: gira tú mismo las dos ruedas y mira cómo cambia el error.
- **[2.5 - El Método del Descenso del Gradiente]({{% relref "/how-machines-think/Chapter 2/metodo-descenso-gradiente/Metodo-del-descenco-del-gradiente.es.md" %}})**: cómo se giran las ruedas de forma automática.
