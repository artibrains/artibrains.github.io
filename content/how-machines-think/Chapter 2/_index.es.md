---
title: "Capítulo 2: Modelos de Aprendizaje Automático"
description: "Entusiasmo y Frustración: Regresión Lineal"
weight: 2
type: "chapter"
slug: "modelos-aprendizaje-automatico"
---

{{< chapter-subtitle >}}Entusiasmo y Frustración: Regresión Lineal{{< /chapter-subtitle >}}

{{< chapter-index-image chapter="2" >}}

Agotado y entre pruebas, Víctor se apoya en Luis y la AIA mientras Javier duda, y la regresión lineal se convierte en el primer logro medible de Minermont.

Este capítulo se centra en la mecánica básica del aprendizaje supervisado con modelos simples: ajustar una recta, elegir una función de coste y optimizar parámetros.

## ¿Qué aprenderás?

Usa las actividades interactivas para construir intuición ajustando parámetros y observando cómo cambia el error.

- **[2.1 Ajustar un Modelo de Regresión Lineal]({{% relref "/how-machines-think/Chapter 2/linear-regression/linear_regresion_game.es.md" %}})**  
   Ajusta manualmente pendiente e intercepto y compara predicciones vs. datos.

- **[2.2 Visualizar el Descenso del Gradiente]({{% relref "/how-machines-think/Chapter 2/metodo-descenso-gradiente/Metodo-del-descenco-del-gradiente.es.md" %}})**  
   Visualiza cómo las actualizaciones iterativas mueven los parámetros hacia menor error.

- **[2.3 ¿Qué es un modelo de IA? Entrenamiento e inferencia]({{% relref "/how-machines-think/Chapter 2/training-inference/training_inference.es.md" %}})**  
   Un modelo como una máquina con ruedas: cómo las ajusta el entrenamiento y cómo las usa la inferencia. Con el vídeo.

- **[2.5 Comparar Funciones de Coste]({{% relref "how-machines-think/Chapter 2/error-comparison/error_comparation.es.md" %}})**  
   Compara MAE vs. MSE y cómo cada una trata outliers.


### Fundamentos matemáticos

- **[📐 Derivadas]({{% relref "how-machines-think/Chapter 2/math/derivatives.es.md" %}})**: Referencia concisa de reglas de derivación y un widget interactivo para calcular $f'(x)$ y explorar explicaciones paso a paso mediante WolframAlpha.
- **[📐 Derivadas parciales y gradiente]({{% relref "how-machines-think/Chapter 2/math/gradients.es.md" %}})**: Desde derivadas parciales hasta el vector gradiente, intuición geométrica y un widget para calcular $\nabla f$ de forma simbólica.


### Pseudocódigo de Algoritmos

- **[📝 Pseudocódigo de Regresión Lineal]({{% relref "/how-machines-think/Chapter 2/code/pseudocode-linear-regression.es.md" %}})**: Pseudocódigo detallado para regresión lineal con ecuación normal y descenso del gradiente.
- **[📝 Pseudocódigo de Descenso del Gradiente]({{% relref "/how-machines-think/Chapter 2/code/pseudocode-gradient-descent.es.md" %}})**: Pseudocódigo paso a paso para descenso del gradiente por lotes, estocástico y mini-lotes.

### Implementación práctica

- **[⚡ Regresión lineal desde cero]({{% relref "/how-machines-think/Chapter 2/code/linear-regresion.es.md" %}})**: Construye un modelo de regresión lineal desde cero, aplicando los conceptos aprendidos a un problema real.
- **[⚡ Regresión lineal con Scikit-Learn]({{% relref "/how-machines-think/Chapter 2/code/linear-regresion-sklearn.es.md" %}})**: Usa la biblioteca estándar de la industria para implementar un modelo de regresión lineal de forma eficiente.
- **[⚡ Regresión lineal múltiple desde cero]({{% relref "/how-machines-think/Chapter 2/code/multiple-linear-regression.es.md" %}})**: Un modelo con cinco variables para las mascarillas de Minermont, el descenso del gradiente con y sin escalado, la solución exacta, la prueba y la diferencia entre ECM y EAM.
- **[⚡ Descenso del gradiente: por lotes, por mini-lotes y estocástico]({{% relref "/how-machines-think/Chapter 2/code/gradient-descent-variants.es.md" %}})**: El descenso del gradiente por lotes, por mini-lotes y estocástico, las épocas, el barajado, la tasa de aprendizaje, los criterios de parada, la inicialización y la reducción de la tasa de aprendizaje.

### Bibliografía y recursos adicionales

- **[📚 Regresión lineal]({{% relref "/how-machines-think/Chapter 2/bibliography/bibliography-linear-regresion.es.md" %}})**: Materiales para profundizar en la regresión lineal, desde la teoría hasta la práctica.
- **[📚 Descenso del gradiente]({{% relref "/how-machines-think/Chapter 2/bibliography/bibliography-gradient-descent.es.md" %}})**: Recursos para entender y aplicar el descenso del gradiente, desde fundamentos hasta técnicas avanzadas de optimización.
