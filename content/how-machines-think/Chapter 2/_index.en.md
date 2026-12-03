---
title: "Chapter 2: Machine Learning Models"
description: "Enthusiasm and Frustration: Linear Regression"
weight: 2
type: "chapter"
slug: "machine-learning-models"
---

{{< chapter-subtitle >}}Enthusiasm and Frustration: Linear Regression{{< /chapter-subtitle >}}

{{< chapter-index-image chapter="2" >}}

Exhausted and buried in trial-and-error, Ethan leans on Noah and AIA while Owen doubts the effort, and linear regression becomes Minermont’s first measurable win.

This chapter focuses on the core mechanics behind supervised learning with simple models: fitting a line, choosing a loss, and optimising parameters.

## What Will You Learn?

Use the interactive activities below to build intuition by manipulating parameters and watching the error change.

- **[2.1 Fit a Linear Regression Model]({{% relref "/how-machines-think/Chapter 2/linear-regression/linear_regresion_game.en.md" %}})**  
   Manually adjust slope and intercept, then compare predictions vs. data.

- **[2.2 Visualize Gradient Descent]({{% relref "/how-machines-think/Chapter 2/metodo-descenso-gradiente/Metodo-del-descenco-del-gradiente.en.md" %}})**  
   See how iterative updates move parameters toward lower error.

- **[2.3 What Is an AI Model? Training and Inference]({{% relref "/how-machines-think/Chapter 2/training-inference/training_inference.en.md" %}})**  
   A model as a machine with dials: how training tunes them and inference uses them. With the video.

- **[2.5 Comparing Cost Functions]({{% relref "how-machines-think/Chapter 2/error-comparison/error_comparation.en.md" %}})**  
   Compare MAE vs. MSE and how each treats outliers.


### Mathematical Foundations

- **[📐 Taking Derivatives]({{% relref "how-machines-think/Chapter 2/math/derivatives.en.md" %}})**: A concise reference of common derivative rules and an interactive widget to compute $f'(x)$ and explore step-by-step explanations via WolframAlpha.
- **[📐 Partial Derivatives and Gradients]({{% relref "how-machines-think/Chapter 2/math/gradients.en.md" %}})**: From partial derivatives to the gradient vector, geometric intuition, and a widget to compute $\nabla f$ symbolically.

### Algorithm Pseudocode

- **[📝 Linear Regression Pseudocode]({{% relref "/how-machines-think/Chapter 2/code/pseudocode-linear-regression.en.md" %}})**: Detailed pseudocode for linear regression with normal equation and gradient descent approaches.
- **[📝 Gradient Descent Pseudocode]({{% relref "/how-machines-think/Chapter 2/code/pseudocode-gradient-descent.en.md" %}})**: Step-by-step pseudocode for batch, stochastic, and mini-batch gradient descent algorithms.

### Practical Implementation

- **[⚡ Linear Regression from Scratch]({{% relref "/how-machines-think/Chapter 2/code/linear-regresion.en.md" %}})**: Build a linear regression model from scratch, applying the concepts learned to a real problem.
- **[⚡ Linear Regression with Scikit-Learn]({{% relref "/how-machines-think/Chapter 2/code/linear-regresion-sklearn.en.md" %}})**: Use the industry-standard library to implement a linear regression model efficiently.
- **[⚡ Multiple Linear Regression from Scratch]({{% relref "/how-machines-think/Chapter 2/code/multiple-linear-regression.en.md" %}})**: A model with five variables for the masks of Minermont, gradient descent with and without scaling, the exact solution, the test and the difference between MSE and MAE.
- **[⚡ Gradient Descent: Batch, Mini-batch and Stochastic]({{% relref "/how-machines-think/Chapter 2/code/gradient-descent-variants.en.md" %}})**: Batch, mini-batch and stochastic gradient descent, epochs, shuffling, the learning rate, stopping criteria, initialization and learning-rate reduction.

### Bibliography and Additional Resources

- **[📚 Linear Regression Resources]({{% relref "/how-machines-think/Chapter 2/bibliography/bibliography-linear-regresion.en.md" %}})**: Deepen your understanding from theory to practice.
- **[📚 Gradient Descent Resources]({{% relref "/how-machines-think/Chapter 2/bibliography/bibliography-gradient-descent.en.md" %}})**: From fundamentals to advanced optimization techniques.
