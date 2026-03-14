# LLM

Large Language Models

---

## Roadmap 

1. Programming
2. Neural Networks
3. How Neural Networks Work
4. Training Neural Networks
5. Training and Using LLMs
6. Key Takeaways

---

### Programming

- Data is transformed by commands
- Logic and data are structured in a language computers understand
- CPU (x86): 4-32 cores, ~4 registers, 1000+ operations
- CPU (ARM): 31 registers, 300-1000 operations
- GPU: 1000+ cores, optimized for parallel matrix calculations

---

### The Limits of Programming

- Recognizing objects in images
- Reading handwritten text
- Translating languages
- Speech recognition and generation

---

### Deep Learning

Neural Networks

<img src="ai.webp" />

---

### Types of Neural Networks

<img src="nn.png" />

---

### How Neural Networks Work

<img src="nn-work.gif" />

---

### Training a Neural Network

<img src="nn-training.gif" />

---

### What LLMs Work With

---

### Tokens

- A limited "vocabulary"
- Usually smaller than a full word (sub-words)
- Represented as binary data

<img src="tokens.png">

---

### Tokens -> Vectors (Embeddings)

- Embeddings are themselves a result of training
- They allow mapping one token to another mathematically
- Dimensions are typically around 1536 or 3072 (OpenAI)
- Example: `[0.52, -0.31,  0.88,  0.10, -0.44,  0.67]`

---

### Vectors (Embeddings)

- Vectors with similar "meanings" are close to each other in vector space
- "cat": `[0.52, -0.31,  0.88,  0.10, -0.44,  0.67]`
- "kitten": `[0.55, -0.29,  0.86,  0.14, -0.41,  0.70]`

<img src="vectors-simple.png" height="430px" />

---

### How LLMs Differ from Other Neural Architectures

- [Attention](https://proceedings.neurips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf) (2017): calculating the "connection" between every token in a sequence.
- Scale (model size + data diversity) -> Emergent properties (2019, GPT-2)

---

### How an LLM Operates

<img src="transformer-prediction.gif">

---

### The Output of an LLM

<img src="tokenized-prompt.png"/>

`dolphin`

---

## Architecture Visualization

https://bbycroft.net/llm

---

### Key Takeaway

An LLM is a program designed to calculate token probabilities.

The probability of a token is determined by:
- The preceding sequence of tokens
- Training data and methodology

---

## Applying This Knowledge

- Why it can't count the "r"s in "strawberry"
- Why it might suggest walking 50m to a car wash to wash your car
- Hallucinations are a fundamental part of the process
- "Reasoning models" generate intermediate "thought" tokens
