---
title: "📝 Pseudocódigo de Regresión Lineal"
weight: 66
description: "El algoritmo formal detrás de la regresión lineal: de los datos a los parámetros óptimos."
date: 
draft: false
slug: "pseudocodigo-regresion-lineal"
---

La regresión lineal es uno de los algoritmos fundamentales del aprendizaje automático. Encuentra la línea (o hiperplano) que mejor se ajusta a los datos minimizando la suma de errores cuadráticos entre las predicciones y los valores reales.

{{< youtube-video url="https://www.youtube.com/watch?v=DpAPCw9lqhE" id="DpAPCw9lqhE" alt="Regresión lineal paso a paso: descenso del gradiente vs. ecuación normal" caption="AIA Básicos · Capítulo 2 — La regresión lineal, paso a paso: descenso del gradiente y ecuación normal, a mano sobre cuatro puntos." >}}

## El Algoritmo


### Solución por Descenso del Gradiente

Cuando el conjunto de datos es muy grande o la inversión de matriz es computacionalmente costosa, usamos descenso del gradiente:

```
ALGORITMO: Regresión Lineal (Descenso del Gradiente)
─────────────────────────────────────────────────────────────────

ENTRADA:
    X: Matriz de características de forma (n_muestras, n_características)
    y: Vector objetivo de forma (n_muestras,)
    α: Tasa de aprendizaje (ej., 0.01)
    max_iteraciones: Número máximo de iteraciones
    tolerancia: Umbral de convergencia (ej., 1e-6)

SALIDA:
    w: Vector de pesos de forma (n_características + 1,)

PROCEDIMIENTO:
    1. Añadir término de sesgo: X_b ← [1, X]
    
    2. Inicializar pesos: w ← ceros(n_características + 1)
    
    3. n ← número de muestras
    
    4. PARA iteración = 1 HASTA max_iteraciones:
        
        a. Calcular predicciones:
           ŷ ← X_b · w
        
        b. Calcular error:
           error ← ŷ - y
        
        c. Calcular gradiente:
           gradiente ← (2/n) · X_bᵀ · error
        
        d. Actualizar pesos:
           w ← w - α · gradiente
        
        e. Verificar convergencia:
           SI ||gradiente|| < tolerancia:
               ROMPER
    
    5. DEVOLVER w
```

### Solución en Forma Cerrada (Ecuación Normal)

La **ecuación normal** es una fórmula que calcula directamente los pesos óptimos de la regresión lineal, sin iteraciones. En la práctica, se construye la matriz con sesgo $X_b$, se aplica $\mathbf{w}^*=(X_b^T X_b)^{-1}X_b^T y$, y con esos pesos se hacen predicciones lineales sobre nuevos datos.

Para un conjunto de datos con $n$ muestras y $m$ características, la regresión lineal encuentra los pesos $\mathbf{w}$ que minimizan el Error Cuadrático Medio (MSE).

```
ALGORITMO: Regresión Lineal (Ecuación Normal)
─────────────────────────────────────────────────────────────────

ENTRADA:
    X: Matriz de características de forma (n_muestras, n_características)
    y: Vector objetivo de forma (n_muestras,)

SALIDA:
    w: Vector de pesos de forma (n_características + 1,)

PROCEDIMIENTO:
    1. Añadir término de sesgo: X_b ← [1, X]  // Anteponer columna de unos
    
    2. Calcular pesos óptimos usando la Ecuación Normal:
       w ← (X_bᵀ · X_b)⁻¹ · X_bᵀ · y
    
    3. DEVOLVER w

PREDICCIÓN:
    Dada una nueva muestra x:
    ŷ ← w₀ + w₁·x₁ + w₂·x₂ + ... + wₘ·xₘ
    // O en forma matricial: ŷ ← [1, x] · w
```


## Fundamento Matemático

La función de coste (Error Cuadrático Medio) que minimizamos es:

$$J(\mathbf{w}) = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 = \frac{1}{n} \sum_{i=1}^{n} (y_i - \mathbf{w}^T \mathbf{x}_i)^2$$

El gradiente de esta función de coste respecto a los pesos es:

$$\nabla_{\mathbf{w}} J = \frac{2}{n} \mathbf{X}^T (\mathbf{X}\mathbf{w} - \mathbf{y})$$

Igualando el gradiente a cero y resolviendo obtenemos la **Ecuación Normal**:

$$\mathbf{w}^* = (\mathbf{X}^T \mathbf{X})^{-1} \mathbf{X}^T \mathbf{y}$$

## Análisis de Complejidad

| Método | Complejidad Temporal | Complejidad Espacial |
|--------|---------------------|---------------------|
| Ecuación Normal | $O(n \cdot m^2 + m^3)$ | $O(m^2)$ |
| Descenso del Gradiente | $O(k \cdot n \cdot m)$ | $O(m)$ |

Donde $n$ = muestras, $m$ = características, $k$ = iteraciones.

## Puntos Clave

1. **Ecuación Normal**: Mejor para conjuntos de datos pequeños a medianos. No requiere hiperparámetros, pero es computacionalmente costosa para muchas características.

2. **Descenso del Gradiente**: Escala mejor a conjuntos de datos grandes. Requiere ajustar la tasa de aprendizaje y los criterios de convergencia.

3. **Escalado de Características**: Siempre normaliza/estandariza las características al usar descenso del gradiente para asegurar una convergencia estable.

## Infografía para imprimir

La regresión lineal, paso a paso, en dos páginas A4: cuatro puntos y la mejor recta, la columna de unos trabajando, el descenso del gradiente y la ecuación normal frente a frente, y un repaso con cinco ideas para ampliar y las palabras clave. Pensada para clase, para repasar o para colgar en la pared.

{{< infographic slug="ch02-pseudocodigo-regresion-lineal" pages="2" title="Infografía: La regresión lineal, paso a paso" >}}

## Referencias

- **Hastie, T., Tibshirani, R., & Friedman, J.** (2009). *The Elements of Statistical Learning*, Capítulo 3. Springer. [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/) 🇬🇧
- **Bishop, C. M.** (2006). *Pattern Recognition and Machine Learning*, Capítulo 3. Springer. 🇬🇧
- **Documentación de scikit-learn**: LinearRegression. [https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares](https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares) 🇬🇧
- **Stanford CS229**: Notas del curso de Machine Learning sobre Regresión Lineal. [https://cs229.stanford.edu/](https://cs229.stanford.edu/) 🇬🇧
