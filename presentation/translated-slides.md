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

### Inspiring nature

Neuron with about 600 incoming connections

<img height="500" src="neuron.jpeg" />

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
- May be smaller than a full word (especially in non-english languages)
- Represented as binary data
- May represent text, image, sound (multimodal LLMs)

<img src="tokens.png">
<img src="tokens2.png">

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

### LLM training simplified

<img src="training.gif" />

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

An LLM is a program that predicts the next token probability based on the preceding sequence of tokens, using correlations learned from the training data

---

## Applying New Knowledge

- Why it can't count the "r"s in "strawberry"
- Why it might suggest walking 50m to a car wash to wash your car
- Hallucinations are a fundamental part of the process
- "Reasoning models" generate intermediate "thought" tokens
- Context and system prompts are the kings
