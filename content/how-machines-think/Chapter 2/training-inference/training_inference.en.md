---
title: "2.3 - What Is an AI Model? Training and Inference"
description: "A model is a machine with dials. Training turns the dials using examples with known answers; inference uses the fixed dials to answer new questions."
weight: 31
draft: false
slug: "what-is-an-ai-model"
---

## A machine with dials

Everyone talks about *training* and *using* AI models. But what is a model, actually?

Think of it as a machine: data goes in, an answer comes out, and in between there are a few **dials** that decide how one becomes the other. Those dials are the model's **parameters**. In linear regression, the simplest model there is, there are only two: the **slope** and the **starting height** of a straight line. A large language model works the same way, just with billions of dials instead of two.

Take the problem Minermont faces in the book: how many masks will the hospital need tomorrow? The input is the number of patients, the output is the number of masks, and the line in between is the model.

{{< youtube-video url="https://www.youtube.com/watch?v=giEqaUJehII" id="giEqaUJehII" alt="What Is an AI Model? Training vs Inference, Explained Simply" caption="AIA Basics · Chapter 2 — What is an AI model? The two phases of every model, with one straight line." >}}

## The two phases of every model

Section 2.3 of the book (*The Two Faces of Machine Learning: Training and Inference*) describes the two moments in the life of any machine learning system.

### Phase 1 — Training: learning the dials

The model is shown **examples whose answers we already know**: in the video, 50 days of (synthetic) hospital records, each with the patients that came in and the masks that were used. For every example we measure how far the model's answer is from the real one — the **error** — and turn the dials a little in the direction that makes it smaller. We repeat until it stops improving.

That process is iterative, it can be expensive, and it happens *before* the model is put to work. In the book it is done with **gradient descent**, which is exactly what tells us which way to turn each dial. For the masks, the trained line ends up at about **0.78 masks per patient plus 27**, and its typical miss is about **9 masks**.

### Phase 2 — Inference: using the fixed dials

Once trained, the dials are **locked**. Now we give the model **new data whose answer we do not know** — 120 patients tomorrow — and it simply computes the result: about **120 masks**. Nothing is learned here and no correct answers are needed; it is fast and cheap, a single calculation.

The prediction is still an **estimate**: it comes with the typical error we measured during training.

| | Training | Inference |
|---|---|---|
| Purpose | Learn the parameters from examples | Apply them to new cases |
| Data | Past examples **with** known answers | New inputs **without** an answer |
| What happens | Measure the error, adjust the dials, repeat | One direct calculation |
| Cost | Intensive (many iterations) | Light (one pass) |
| Result | A model with tuned parameters | A prediction or a decision |

The two phases are not isolated: the predictions made during inference, once checked against what really happened, become new examples for the next round of training.

## Printable infographic

The whole video on two US Letter pages: the problem, the machine with its two dials, the two phases, and a review with five ideas the video had no room for, the key words and the chapters. Made for class, for revision, or for the wall.

{{< infographic slug="ch02-what-is-an-ai-model" pages="2" title="Infographic: What Is an AI Model?" >}}

{{% notice style="info" title="In the book" %}}
This page accompanies **section 2.3, *Refining the model*** of *Artificial Brains: How Machines Learn to Think*, where Hazel Goodwin's notes for the AIA lay out the training and inference cycle with the hospital supply example.
{{% /notice %}}

## Keep going

- **[📝 Linear Regression Pseudocode]({{% relref "/how-machines-think/Chapter 2/code/pseudocode-linear-regression.en.md" %}})**: the training phase written as an algorithm.
- **[2.1 - Linear Regression Game]({{% relref "/how-machines-think/Chapter 2/linear-regression/linear_regresion_game.en.md" %}})**: turn the two dials yourself and watch the error change.
- **[2.5 - The Gradient Descent Method]({{% relref "/how-machines-think/Chapter 2/metodo-descenso-gradiente/Metodo-del-descenco-del-gradiente.en.md" %}})**: how the dials are turned automatically.
