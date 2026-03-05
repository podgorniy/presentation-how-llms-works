We use LLMs daily. We hear stories of LLMs creating their own religion or launching nukes. But do we understand which of these assumptions are ungrounded and which are? After this talk you'll be more informed than 99% of people who discuss LLMs.

---

## 1. Classical programming (~2 min)

Rules (code) + Data (input) = Answer (output).

Think of a robot which can only go straight and turn. You give it instructions: "go straight, turn right, go straight, turn left." This is classical programming. A CPU executes billions of such operations per second. Works great for structured problems with clear rules.

**Calculator**: you write explicit rules — if operator is `+`, add the numbers; if `/`, divide. Every case is hand-coded. Works perfectly because math has clear rules.

**Traffic light controller**: green for 60s, yellow for 5s, red for 60s. Simple state machine. No ambiguity, no judgment needed.

But some problems don't have clear rules. How do you write instructions to recognise a cat in a photo? Or understand a sentence in English?

---

## 2. Machine learning & neural networks (~3 min)

Instead of writing rules, we show the computer thousands of examples and let it figure out the rules itself.

Data (input) + Answers (output) = Rules (model).

Inspired by neurons in the brain: create a program with many connections and a way to control (weights) how signals pass between them. Give it examples, compare its output to the correct answer, adjust the weights. Repeat millions of times until it gets good.

This is how image recognition, speech recognition, and translation work.

**Spam filter**: show the model 100,000 emails labeled "spam" or "not spam." It discovers patterns itself — certain words, sender patterns, link density. No human wrote a rule saying "if email contains 'Nigerian prince', it's spam." The model figured that out.

**Recommendation systems** (Netflix/YouTube): you don't write rules like "if user watched 3 horror movies, suggest horror." Instead, you feed it millions of user-viewing histories and it learns patterns like "people who watched X also watched Y" — connections no human would think to code.

---

## 3. How LLMs work (~10 min)

LLMs are a specific kind of neural network trained on text. Here's what happens when you type a message into ChatGPT:

### Tokenisation (~2 min)

Computers don't understand words. So the first step is to break text into small pieces called tokens. A token is roughly a common syllable or short word.

"I love chatting with AI" → ["I", " love", " chat", "ting", " with", " AI"]

Each token gets a number (ID). The model works entirely with these numbers, not letters.

**"Strawberry"** → `["St", "raw", "berry"]` — the model never sees the word as individual letters s-t-r-a-w-b-e-r-r-y. It sees three chunks. This is why if you ask "how many R's in strawberry?" it struggles — it literally cannot see the individual letters.

**Non-English text gets chopped up worse.** "Привет" (Russian for "hello") might become 3-4 tokens, while English "hello" is just 1. This means the model "spends" more of its capacity on the same content in other languages, making it less capable in them.

### Vectorisation / Embeddings (~2 min)

A single number isn't enough to capture meaning. So each token ID gets converted into a long list of numbers (a vector), say 4096 numbers. This is the token's "embedding."

The magic: tokens with similar meanings end up with similar vectors. "King" and "queen" are close. "King" and "banana" are far apart.

These vectors capture relationships: king - man + woman ≈ queen.

**Country–capital pairs** form parallel lines in vector space: the direction from "France" to "Paris" is roughly the same as from "Japan" to "Tokyo." The model learned geography from text patterns alone.

**"Puppy" is between "dog" and "baby"** in vector space — it's a young dog, so it shares properties with both concepts. Similarly, "kitten" sits between "cat" and "baby." These relationships were never programmed; they emerged from seeing billions of sentences.

### Attention (~3 min)

Here's the key insight that made LLMs possible. When processing a word, the model needs to understand context.

"The bank of the river" vs "I went to the bank."

Attention lets each token look at every other token and decide: "which of these other words are important for understanding me right now?" The word "bank" pays attention to "river" in the first sentence and to "went" in the second, and gets a different meaning each time.

This happens across many "heads" in parallel, each one focusing on different types of relationships (grammar, meaning, position, etc.).

**Pronoun resolution**: "The trophy didn't fit in the suitcase because **it** was too big." What does "it" refer to? Attention lets "it" look back at both "trophy" and "suitcase" and figure out that "too big" makes sense with "trophy," not "suitcase." Change to "too small" and attention flips the reference.

**"Apple released a new product" vs "I ate a delicious apple."** The word "apple" attends to "released" and "product" in the first sentence (→ company) and to "ate" and "delicious" in the second (→ fruit). Same word, completely different internal representation thanks to attention.

### The generation loop (~3 min)

Now the big reveal: an LLM just predicts the next token. That's it. The entire model is a next-token predictor.

You type: "The capital of France is"
The model processes all tokens, and outputs a probability for every possible next token:
- "Paris" → 97%
- "Lyon" → 0.5%
- "banana" → 0.0001%

It picks "Paris". Then it feeds the whole sequence including "Paris" back in and predicts the next token. And the next. And the next. One token at a time.

This is why it's called a "language model" — it models the probability of language, word by word.

**Temperature controls randomness.** "I went to the ___" → at temperature 0 (deterministic): always "store" (most common). At higher temperature: might say "moon," "dentist," "party." This is why you sometimes get creative answers and sometimes boring ones — it's a dial on the probability distribution.

**Hallucination is a feature, not a bug** of this architecture. If you ask "Who wrote the book 'The Silicon Minds of Mars'?" — the model has no mechanism to say "I don't know this." It just predicts the most probable next tokens, which might be a plausible-sounding but completely invented author name. It's pattern-completing, not fact-checking.

---

## 4. Seven implications of this architecture (~5 min)

1. **It can't count letters in "strawberry."** Tokens ≠ letters. The model sees `["St", "raw", "berry"]`, not individual characters. Any task requiring character-level inspection (counting letters, reversing words letter by letter, anagrams) is fighting the architecture.

2. **It's a hostage to its context window.** The model only "knows" what's in its current prompt + training data. If you paste in wrong information ("the capital of France is Berlin"), it will happily work with that. It has no way to independently verify claims in the context — attention just connects tokens to tokens.

3. **It might advise you to walk to the carwash.** It has no model of your physical world. It doesn't know where you live, how far the carwash is, or that you have a car. It generates plausible text based on patterns. "How do I wash my car?" → patterns suggest mentioning a carwash. It's not thinking about your situation.

4. **It's confidently wrong at the same rate it's confidently right.** There's no internal "uncertainty meter." The mechanism for saying "Paris is the capital of France" is identical to the mechanism for saying "The Great Wall of China is visible from space." Both are just next-token predictions. It doesn't flag one as fact and the other as myth.

5. **Longer conversations degrade quality.** Attention must look at every token in the context. As conversations grow, the model has more tokens competing for attention, and important early details can get diluted. This is why it sometimes "forgets" instructions you gave at the start of a long chat.

6. **It's much better at recognition than generation.** Asking "Is this code correct?" works better than "Write correct code." Why? When checking existing code, the patterns to match are constrained by the code in front of it. When generating from scratch, every token is a free choice where errors can compound. Same architecture, different difficulty level.

7. **It doesn't understand — it pattern-matches.** Ask it to continue the sequence "2, 4, 8, 16, ___" and it says 32. Looks like understanding. But ask "What's heavier, 1kg of steel or 1kg of feathers?" and older models said steel — because in its training data, the pattern "steel is heavier than feathers" appeared far more often than the correct reasoning. It's matching patterns, not reasoning from principles.

---

## Wrap-up (~1 min)

So when you chat with ChatGPT, what's actually happening:
1. Your text gets split into tokens
2. Tokens become vectors that capture meaning
3. Attention lets every token understand its context
4. The model predicts the most likely next token
5. Repeat step 1-4 until the response is complete

It doesn't "think." It doesn't "know." It predicts the next word based on patterns in the text it was trained on. Incredibly useful — but important to understand what it is and what it isn't.
