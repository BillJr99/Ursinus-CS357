---
layout: textbook
permalink: /Tutorials/AIByHand
title: 'CS357: Foundations of Artificial Intelligence - AI by Hand: From Tokens to a Neural Network'
info:
  coursenum: CS357
  purpose: "Trace a prompt from text to probabilities, then check your arithmetic in Python."
  eyebrow: "Tutorial"
tags:
- ai-by-hand
- fundamentals
- softmax
- embeddings
- attention
redirect_from:
  - /Tutorials/TextGenToNN
---

## Follow one generation step

Draw this path on paper.  Mark where you think a different word could appear on a second run.

**Text → token IDs → embedding lookup → attention and network layers → logits → probabilities → chosen token → text**

The tokenizer splits text into pieces and assigns each an ID.  An ID identifies a row of learned numbers called an **embedding**.  The model uses context to update those vectors and produces one score, or **logit**, per possible next token.  Sampling picks a token.  Append it to the prompt and run the loop again.

Use Python 3.10 or later in a notebook or script.  The vector examples use NumPy.  Work each example on paper before running its cell.  Compare intermediate values so you can find the first place your trace differs.

## Part 1. Split text into tokens

Start with the letters in “the thing”.  Keep the space as a boundary.  Apply each rule everywhere it fits before starting the next rule.

| Merge | First word | Second word |
|---|---|---|
| Start | t h e | t h i n g |
| t + h | th e | th i n g |
| th + e | the | th i n g |
| i + n | the | th in g |
| in + g | the | th ing |

You finish with three tokens.  No rule joins `th` and `ing`.  If you got two tokens, check where you assumed a whole word had to be one piece.

Byte-pair encoding (BPE) learns a list like this by repeatedly joining the most frequent adjacent pair in training text.  Once learned, the rules stay fixed during generation.  Try removing the last rule and count again.

### What if the tokenizer has never seen the word?

Train a second tokenizer on five copies of `low`, two of `lower`, six of `newest` and three of `widest`. Mark each word ending with `</w>`. Both `e s` and `s t` occur nine times. Break the tie by taking the first pair you encounter. Learn three merges, then stop training.

Now try `lowest`. It never appeared in the training text. Follow the learned rules in order.

| Step | Pieces left |
|---|---|
| Start with characters and the end marker. | `l o w e s t </w>` |
| Join `e` and `s`. | `l o w es t </w>` |
| Join `es` and `t`. | `l o w est </w>` |
| Join `est` and the end marker. | `l o w est</w>` |

You can recognize the ending from `newest` and `widest`. The three letters in `low` still take three tokens because none of the three rules joins them. Count the ending as one more token. You have represented an unfamiliar word in four familiar pieces.

## Part 2. Compare two embeddings

An embedding is a row of weights learned from text.  For example, token 464 could look up the row `[0.2, -1.1, 0.7, 0.3]`.  The ID itself tells you nothing about similarity.  Cosine similarity compares the directions of two rows.

1. Multiply corresponding entries of `a = [2, 1, 0, 2]` and `b = [1, 1, 1, 1]`.  You get 2, 1, 0 and 2.
2. Add the products.  The dot product is 5.
3. Square each entry in a vector, add the squares and take the square root.  The lengths are 3 and 2.
4. Divide 5 by the product of the lengths.  You should get about 0.833.

Predict what happens if you triple every coordinate of a vector.  Run the check.

<!-- run: id=cs357-tut-aibyhand-1 viz=env -->
```python
import numpy as np

a = np.array([2.0, 1.0, 0.0, 2.0])
b = np.array([1.0, 1.0, 1.0, 1.0])

def cosine_sim(x, y):
    return np.dot(x, y) / (np.linalg.norm(x) * np.linalg.norm(y))

print(f"cos(a, b) = {cosine_sim(a, b):.3f}")
print(f"cos(a, 3a) = {cosine_sim(a, 3*a):.3f}")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-aibyhand-1) <!-- code-viz link -->

The second result is 1.000.  Scaling changed length and preserved direction.  If your similarity exceeds one, check both lengths in the denominator.  A high score measures closeness in this representation.  Ask what patterns in the training text made the rows close.

## Part 3. Give a word context

What should “bank” borrow from “river” and “loan”?  In this toy attention head the **query** asks what matters, each **key** offers a match and each **value** supplies the information to mix.

| Token | Key | Value |
|---|---|---|
| river | [1, 0] | [1, 1] |
| bank | [0, 1] | [2, 0] |
| loan | [1, 1] | [0, 2] |

Take the dot product of the bank query `[1, 1]` with each key.  You get 1, 1 and 2.  Divide each by the square root of the key dimension, here two.  This gives 0.707, 0.707 and 1.414.

**Softmax** turns scores into shares.  Exponentiate each score and divide by the sum of the exponentials.  Subtracting the largest score from every score before exponentiating keeps the numbers manageable and gives the same shares.

<!-- run: id=cs357-tut-aibyhand-2 viz=env -->
```python
import numpy as np

q = {"river": np.array([1., 0.]), "bank": np.array([1., 1.]), "loan": np.array([0., 1.])}
k = {"river": np.array([1., 0.]), "bank": np.array([0., 1.]), "loan": np.array([1., 1.])}
v = {"river": np.array([1., 1.]), "bank": np.array([2., 0.]), "loan": np.array([0., 2.])}
tokens = ["river", "bank", "loan"]

def softmax(z):
    e = np.exp(z - z.max())          # subtract the max for numerical stability
    return e / e.sum()

scores  = np.array([q["bank"] @ k[t] for t in tokens]) / np.sqrt(2)
weights = softmax(scores)
new_bank = sum(w * v[t] for w, t in zip(weights, tokens))

print("raw/scaled scores :", np.round(scores, 3))
print("softmax weights   :", np.round(weights, 3))
print("new bank vector   :", np.round(new_bank, 3))
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-aibyhand-2) <!-- code-viz link -->

The weights are about 0.248, 0.248 and 0.503.  Each value contributes its weight times each coordinate.  The new bank vector is about `[0.745, 1.255]`.  If your vector differs, check that you mixed values and kept full precision until the end.  Change the query to favor the first key.  Which weight shifts?

## Part 4. From scores to a next token

At the output, softmax distributes probability over possible next tokens.  Divide each logit by a positive **temperature** before applying softmax.  With logits 4, 2 and 1 at temperature 1, the first token gets about 0.844 of the probability.

<!-- run: id=cs357-tut-aibyhand-3 viz=env -->
```python
import numpy as np

logits = np.array([4.0, 2.0, 1.0])

for T in [0.5, 1.0, 2.0]:
    scaled = logits / T
    exp_scaled = np.exp(scaled)
    probs = exp_scaled / exp_scaled.sum()
    print(f"T={T}: {probs.round(3)}")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-aibyhand-3) <!-- code-viz link -->

Check the first column.  It moves from about 0.980 to 0.844 to 0.629 as temperature rises.  Higher temperature spreads probability across more choices.  The weights and logits stayed fixed.  The random draw happens after this calculation.  At temperature zero choose the largest logit directly.  Dividing by zero would fail.

Try predicting which row would produce the most varied answers across repeated samples.  Why might the most probable answer still be wrong?

## Part 5. Trace a forward pass

Inside a network, a neuron multiplies each input by its weight, adds the products and adds a bias.  That sum is its **pre-activation**.  The ReLU function keeps positive sums and replaces negative sums with zero.  This gives the network a nonlinear step.

Trace the input `[1, 1]` through two hidden neurons and one output.

| Neuron | Weighted sum with bias | Value passed on |
|---|---|---|
| First | 2 × 1 − 1 × 1 − 0.5 = 0.5 | 0.5 |
| Second | −1 × 1 + 1 × 1 − 0.5 = −0.5 | 0 |
| Output | 2 × 0.5 + 1 × 0 + 1 | 2 |

<!-- run: id=cs357-tut-aibyhand-5 viz=env -->
```python
W1 = [[2.0, -1.0], [-1.0, 1.0]]
b1 = [-0.5, -0.5]
V, c = [2.0, 1.0], 1.0

def forward(x):
    pre = [W1[j][0]*x[0] + W1[j][1]*x[1] + b1[j] for j in range(2)]
    h = [max(0.0, p) for p in pre]
    y = V[0]*h[0] + V[1]*h[1] + c
    print(f"x={x}  pre={pre}  h={h}  y={y}")

forward([1.0, 1.0])
forward([0.0, 2.0])
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-aibyhand-5) <!-- code-viz link -->

For the second input, check that the first neuron shuts off and the output is 2.5.  If a negative value reaches the output weights, apply ReLU to the hidden sums first.

### Read a network visualization

A weight heatmap shows the connection strengths.  An activation heatmap shows which neurons responded to a particular input.  Compare two inputs while holding the weights fixed.  The next network uses different weights from the first one.  Draw a row for each input with columns for the two sums, two activations and output.

<!-- run: id=cs357-tut-textgen2nn-1 viz=env -->
```python
W1 = [[0.5, 1.0],    # weights into h1
      [1.0, -1.0]]   # weights into h2
b1 = [-0.5, 0.5]
V  = [1.5, 2.0]      # weights into output
c  = 0.25

def relu(z):
    return max(0.0, z)

def forward(x, verbose=True):
    pre = [W1[j][0]*x[0] + W1[j][1]*x[1] + b1[j] for j in range(2)]
    h   = [relu(p) for p in pre]
    y   = V[0]*h[0] + V[1]*h[1] + c
    if verbose:
        print(f"x = {x}")
        for j in range(2):
            print(f"  h{j+1}: pre = {W1[j][0]}*{x[0]} + {W1[j][1]}*{x[1]} + {b1[j]} = {pre[j]:+.2f}"
                  f"  -> ReLU -> {h[j]:.2f}")
        print(f"  y  = {V[0]}*{h[0]:.2f} + {V[1]}*{h[1]:.2f} + {c} = {y:.2f}\n")
    return y

for x in [(1.0, 2.0), (2.0, 1.0), (0.0, 0.0)]:
    forward(list(x))
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-textgen2nn-1) <!-- code-viz link -->
{% include pyrun.html %}

For `[1, 2]` the hidden values are 2 and 0 and the output is 3.25.  Compare your other rows with the printed trace.  If a neuron is quiet for one input, use another row to decide whether it ever contributes.

Return to the generation path.  Identify the learned lookup, the operation that mixes context, and the point at which the same scores can yield different words.  Use the worksheet below to extend the trace to a training step.

## Reflection Prompt

The practice exercises and reflections here are optional.  You do not submit them for a grade.

### Hand calculations

**Personal level:** Which of the five computations surprised you most when you did it on paper: that a tokenizer is only a list of merges, that attention is a weighted average, that temperature is a division, or that a forward pass is a trace table?  What did you believe the model was doing before?

**Technical level:** Every computation on this page runs on fixed numbers.  Name the one place in the whole generation loop where randomness enters, and explain why setting temperature to 0 there does not make the model correct, only consistent.

**Societal level:** The vectors in Part 2 were invented for the example.  Real embeddings are learned from human-written text, including that text's biases.  If a resume-screening system ranks applicants by cosine similarity to current high performers, which of the four lines of the cosine computation is where historical bias enters, and what safeguard would you design?

### Generation and hidden layers

*Personal:* Today a "language model" resolved into arithmetic you can do by hand.  Did opening the box make the technology feel more trustworthy to you, less, or differently trustworthy?  Name one belief about AI you held two weeks ago that a trace table would have corrected.

*Technical:* Where does the randomness enter the generation pipeline, and (just as importantly) where does it NOT? List every stage from the generation path in two columns (deterministic / random), and explain why setting temperature to zero changes the *sampling* column but leaves every weight, embedding, and logit untouched.

*Societal:* An embedding is a learned representation, and it is learned from human-written text.  If the training text associates certain occupations more often with certain groups of people, where in today's pipeline does that association come to live, and why won't adjusting temperature remove it?  (We will measure exactly this in the bias unit.)

## Further Reading

- [Neural Network by Hand worksheet (PDF)]({{ site.baseurl }}/files/activity-neuralnets/nn_by_hand_quadratic_full.pdf), the printable forward-pass and training-step worksheet that extends Part 5.
- Tom Yeh.  *AI by Hand*, Volume 1: https://www.scribd.com/document/726922630/AI-by-Hand-Vol-1.  Softmax, embedding, dot-product, and attention worksheets in the same style as this article.
- [Tokens, Embeddings, and Attention]({{ site.baseurl }}/Tutorials/SamplingAndTemperature#part-iv-tokens-embeddings-and-attention), the companion concept article for Parts 1 through 3.
- [Sampling and Temperature]({{ site.baseurl }}/Tutorials/SamplingAndTemperature), the companion concept article for Part 4.
- [Sentence Prediction with BERT notebook](https://www.billmongan.com/Ursinus-CS357/files/notebooks/Sentence_Prediction_with_BERT.ipynb), a runnable companion that shows contextual embeddings in action.
- Jay Alammar.  "The Illustrated Word2Vec" (online).  A visual introduction to embedding geometry.
- Reimers and Gurevych.  "Sentence-BERT." *EMNLP* (2019).  How sentence-level embeddings are trained.
- Ari Holtzman et al.  "The Curious Case of Neural Text Degeneration."  *ICLR* (2020).  The paper that introduced nucleus sampling.
- Tom Yeh.  *AI by Hand*, neural network and softmax worksheets.
- 3Blue1Brown.  "But what is a neural network?"  (video series on neural networks, gradient descent, and transformers).
- Michael Nielsen.  *Neural Networks and Deep Learning*, Chapter 1. http://neuralnetworksanddeeplearning.com/chap1.html
- Andrej Karpathy.  "The spelled-out intro to neural networks and backpropagation: building micrograd."  (video).
- Melanie Mitchell.  *AI: A Guide for Thinking Humans*, Chapter 2.
