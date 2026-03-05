We use LLMs daily. We hear stories of LLMs creating their own religion or launching nukes. But do we understand which of these assumptions are ungrounded and which are? After this talk you'll be more informed than 99% of people who discuss LLMs.

---

## 1. Classical programming (~2 min)

Rules (code) + Data (input) = Answer (output).

Think of a robot which can only go straight and turn. You give it instructions: "go straight, turn right, go straight, turn left." This is classical programming. A CPU executes billions of such operations per second. Works great for structured problems with clear rules.

But some problems don't have clear rules. How do you write instructions to recognise a cat in a photo? Or understand a sentence in English?

---

## 2. Machine learning & neural networks (~3 min)

Instead of writing rules, we show the computer thousands of examples and let it figure out the rules itself.

Data (input) + Answers (output) = Rules (model).

Inspired by neurons in the brain: create a program with many connections and a way to control (weights) how signals pass between them. Give it examples, compare its output to the correct answer, adjust the weights. Repeat millions of times until it gets good.

This is how image recognition, speech recognition, and translation work.

---

## 3. How LLMs work (~10 min)

LLMs are a specific kind of neural network trained on text. Here's what happens when you type a message into ChatGPT:

### Tokenisation (~2 min)

Computers don't understand words. So the first step is to break text into small pieces called tokens. A token is roughly a common syllable or short word.

"I love chatting with AI" → ["I", " love", " chat", "ting", " with", " AI"]

Each token gets a number (ID). The model works entirely with these numbers, not letters.

### Vectorisation / Embeddings (~2 min)

A single number isn't enough to capture meaning. So each token ID gets converted into a long list of numbers (a vector), say 4096 numbers. This is the token's "embedding."

The magic: tokens with similar meanings end up with similar vectors. "King" and "queen" are close. "King" and "banana" are far apart.

These vectors capture relationships: king - man + woman ≈ queen.

### Attention (~3 min)

Here's the key insight that made LLMs possible. When processing a word, the model needs to understand context.

"The bank of the river" vs "I went to the bank."

Attention lets each token look at every other token and decide: "which of these other words are important for understanding me right now?" The word "bank" pays attention to "river" in the first sentence and to "went" in the second, and gets a different meaning each time.

This happens across many "heads" in parallel, each one focusing on different types of relationships (grammar, meaning, position, etc.).

### The generation loop (~3 min)

Now the big reveal: an LLM just predicts the next token. That's it. The entire model is a next-token predictor.

You type: "The capital of France is"
The model processes all tokens, and outputs a probability for every possible next token:
- "Paris" → 97%
- "Lyon" → 0.5%
- "banana" → 0.0001%

It picks "Paris". Then it feeds the whole sequence including "Paris" back in and predicts the next token. And the next. And the next. One token at a time.

This is why it's called a "language model" — it models the probability of language, word by word.

---

## Wrap-up (~1 min)

So when you chat with ChatGPT, what's actually happening:
1. Your text gets split into tokens
2. Tokens become vectors that capture meaning
3. Attention lets every token understand its context
4. The model predicts the most likely next token
5. Repeat step 1-4 until the response is complete

It doesn't "think." It doesn't "know." It predicts the next word based on patterns in the text it was trained on. Incredibly useful — but important to understand what it is and what it isn't.
