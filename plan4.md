We use LLMs daily. We hear stories of LLMs creating their own religion or launching nukes. But do we understand which of these assumptions are ungrounded and which are? After this talk you'll be more informed than 99% of people who discuss LLMs.

---

## 1. Classical programming (~2 min)

Rules (code) + Data (input) = Answer (output).

Think of a robot which can only go straight and turn. You give it instructions: "go straight, turn right, go straight, turn left." This is classical programming. A CPU executes billions of such operations per second. Works great for structured problems with clear rules.

**Calculator**: you write explicit rules — if operator is `+`, add the numbers; if `/`, divide. Every case is hand-coded. Works perfectly because math has clear rules.

**Traffic light controller**: green for 60s, yellow for 5s, red for 60s. Simple state machine. No ambiguity, no judgment needed.

But some problems don't have clear rules. How do you write instructions to recognise a cat in a photo? Or understand a sentence in English?

---

## 2. Machine learning & neural networks (~7 min)

Instead of writing rules, we show the computer thousands of examples and let it figure out the rules itself.

Data (input) + Answers (output) = Rules (model).

### What is a neural network?

Inspired by neurons in the brain. A neuron in your brain does something simple: it receives signals from other neurons, and if the combined signal is strong enough, it fires and sends a signal forward. An artificial neural network works the same way.

Imagine a network with three layers. The input layer receives data — say, pixel brightness values of an image. The output layer produces an answer — "cat" or "dog." In between are hidden layers where the actual pattern recognition happens.

Every connection between neurons has a **weight** — a number that controls how much signal passes through. A high weight means "this connection matters a lot." A low weight means "mostly ignore this." The network's entire knowledge is stored in these weights. A model like GPT-4 has hundreds of billions of weights.

Think of it like a mixing board in a music studio. Each slider (weight) controls how much of one signal feeds into the next. The right combination of slider positions produces the right output. Training is the process of finding the right positions for billions of sliders.

### Training: how the network learns

Training is showing the network examples and adjusting weights until it gets good answers.

**Step 1: Forward pass — make a guess.** Feed an image of a cat into the network. Signals flow forward through the layers, modified by weights at each connection. The output layer produces a guess: "70% dog, 30% cat." That's wrong.

**Step 2: Calculate the error.** Compare the guess to the correct answer. The correct answer is "cat" (100% cat, 0% dog). The error is the difference: the network was 70% off on "dog" and 70% off on "cat."

**Step 3: Backpropagation — figure out who's responsible.** This is the key trick. The algorithm traces backward through the network asking: "which weights contributed most to this error?" It's like a detective working backwards from a wrong answer to find which connections led the network astray.

**Step 4: Adjust the weights.** Nudge each weight a tiny bit in the direction that would reduce the error. Connections that pushed toward "dog" get weakened slightly. Connections that would have pushed toward "cat" get strengthened slightly.

**Step 5: Repeat.** Do this for millions of images. Each time, the weights shift a tiny amount. Gradually, the network develops internal patterns: early layers learn to detect edges, middle layers combine edges into shapes (ears, whiskers), later layers combine shapes into concepts ("cat face"). No one programmed these features — they emerged from weight adjustments.

**Analogy: learning to throw darts.** Your first throw misses the bullseye. Your brain calculates the error (too far left) and adjusts your arm muscles (weights) slightly. After thousands of throws, you're accurate. You never learned explicit rules about arm angles and force — your neural network (the real one in your brain) adjusted its own weights through trial and error.

### Inference: using the trained network

Once trained, the network is frozen — weights don't change anymore. Now it just does Step 1 (the forward pass) on new data it has never seen.

You show it a new photo of a cat it was never trained on. Signals flow through the same weights. Because training shaped those weights to recognise cat-like patterns (pointy ears, whiskers, fur texture), the output says "95% cat." The network generalises — it doesn't memorise specific cats, it learned what "cat-ness" looks like.

This is inference: the frozen network applying its learned patterns to new inputs. It's much faster than training because there's no error calculation, no backpropagation, no weight updates. Just a single forward pass.

**Training vs inference cost:** training GPT-4 took months on thousands of GPUs and cost over $100 million. A single inference (one response to your message) takes seconds on a few GPUs and costs fractions of a cent. You train once, then infer millions of times.

### Examples

**Spam filter**: show the model 100,000 emails labeled "spam" or "not spam." It discovers patterns itself — certain words, sender patterns, link density. No human wrote a rule saying "if email contains 'Nigerian prince', it's spam." The model figured that out. During inference, each new email gets a single forward pass and a verdict: spam or not.

**Recommendation systems** (Netflix/YouTube): you don't write rules like "if user watched 3 horror movies, suggest horror." Instead, you feed it millions of user-viewing histories and it learns patterns like "people who watched X also watched Y" — connections no human would think to code.

**Photo recognition on your phone.** Apple/Google trained a network on millions of labeled photos. That training happened on their servers. The trained model was then shipped to your phone, where it runs inference locally — classifying each new photo you take in milliseconds. This is why your phone can sort photos by "beach," "food," "dog" without sending them to the cloud.

**Voice assistants (Siri/Alexa).** You say "Hey Siri, set a timer for 10 minutes." A neural network converts the raw sound wave into text. It was trained on millions of audio clips paired with transcriptions — people with different accents, speaking speeds, background noise levels. It learned that a certain pattern of sound frequencies means "timer" regardless of whether a child or an elderly person says it. During inference, your spoken words get a forward pass and become text in real time.

**Google Translate.** Early translation systems used hand-written grammar rules — thousands of rules per language pair, and they still sounded robotic. Neural machine translation replaced all of that: train on millions of sentence pairs (English↔French, English↔Japanese, etc.) and the network learns grammar, idioms, and word order on its own. It even learned to translate between language pairs it was never explicitly trained on — if it knows English↔Korean and English↔Japanese, it can do Korean↔Japanese by routing through its internal representation.

**Self-driving cars (Tesla Autopilot).** Cameras capture the road. A neural network was trained on millions of labeled frames: "this cluster of pixels is a pedestrian," "this is a stop sign," "this is a lane line." During inference — at 30+ frames per second — the frozen model classifies everything in view and feeds that to the driving logic. No one wrote a rule "if red octagon, stop." The network learned to recognise stop signs in rain, at night, partially hidden by a tree — situations too varied for hand-coded rules.

**Medical imaging (X-rays, MRIs).** Radiologists trained a network on hundreds of thousands of X-rays labeled "tumour" or "no tumour." The network learned to spot patterns that sometimes even experienced doctors miss — subtle density changes, tiny irregularities in tissue texture. During inference, a new X-ray gets a forward pass and the model highlights suspicious areas. It doesn't replace the doctor — it's a second pair of eyes that never gets tired and never rushes.

**Credit card fraud detection.** Your bank's neural network was trained on millions of transactions labeled "legitimate" or "fraudulent." It learned patterns like: a purchase in New York followed by another in Singapore 30 minutes later is suspicious; buying gas at 3 AM in a city you've never visited is unusual. During inference, every single card transaction you make gets a forward pass in milliseconds. If the output says "high fraud probability," your card gets declined before the thief can walk away.

---

## 3. How LLMs work (~12 min)

LLMs are a specific kind of neural network trained on text. Here's what happens when you type a message into ChatGPT:

### Tokenisation (~2 min)

Computers don't understand words. So the first step is to break text into small pieces called tokens. A token is roughly a common syllable or short word.

"I love chatting with AI" → ["I", " love", " chat", "ting", " with", " AI"]

Each token gets a number (ID). The model works entirely with these numbers, not letters.

**"Strawberry"** → `["St", "raw", "berry"]` — the model never sees the word as individual letters s-t-r-a-w-b-e-r-r-y. It sees three chunks. This is why if you ask "how many R's in strawberry?" it struggles — it literally cannot see the individual letters.

**Non-English text gets chopped up worse.** "Привет" (Russian for "hello") might become 3-4 tokens, while English "hello" is just 1. This means the model "spends" more of its capacity on the same content in other languages, making it less capable in them.

### Vectorisation / Embeddings (~4 min)

A single number isn't enough to capture meaning. So each token ID gets converted into a long list of numbers (a vector), say 4096 numbers. This is the token's "embedding."

#### How are vectors created?

Initially, every token gets a random vector — just 4096 random numbers. At this point, "king" and "banana" look equally meaningless.

Then training begins. The model reads billions of sentences and tries to predict the next word. Every time it gets it wrong, it adjusts — not just the prediction weights, but also the vectors themselves. If "cat" and "dog" keep appearing in similar contexts ("The ___ sat on the mat", "I fed my ___"), their vectors get nudged closer together. If "cat" and "algebra" never share contexts, they drift apart.

After seeing billions of sentences, the vectors settle into a structure where position = meaning. No one programmed these positions. They emerged from one simple signal: which words appear near which other words.

#### What's needed to create good vectors?

**Massive text data.** The more varied the text, the richer the relationships. This is why models are trained on books, Wikipedia, forums, code, news — each source adds new dimensions of meaning.

**A large vector size.** 4096 numbers means 4096 dimensions to encode meaning in. More dimensions = more nuance. With only 2 dimensions you could capture "living vs non-living" and "big vs small." With 4096, you can capture subtle distinctions like formality, sentiment, domain, tense, and thousands of other properties — most of which don't have human labels. The model discovers its own useful dimensions.

#### The resulting structure

The magic: tokens with similar meanings end up with similar vectors. "King" and "queen" are close. "King" and "banana" are far apart.

These vectors capture relationships: king - man + woman ≈ queen.

**Country–capital pairs** form parallel lines in vector space: the direction from "France" to "Paris" is roughly the same as from "Japan" to "Tokyo." The model learned geography from text patterns alone.

**"Puppy" is between "dog" and "baby"** in vector space — it's a young dog, so it shares properties with both concepts. Similarly, "kitten" sits between "cat" and "baby." These relationships were never programmed; they emerged from seeing billions of sentences.

#### Where else are vectors/embeddings used?

This idea goes far beyond LLMs. Anytime you need a computer to understand "similarity," vectors are the tool.

**Search engines.** When you Google something, your query and every webpage get converted into vectors. The engine finds pages whose vectors are closest to your query's vector — this is why Google understands "cheap flights to London" even if the page says "affordable airfare to the UK." The vectors for "cheap" and "affordable" are close.

**Spotify / music recommendations.** Every song is a vector based on its audio features and listening patterns. "People who liked this song also liked that song" — the songs end up close in vector space. Your "Discover Weekly" is essentially: find songs whose vectors are near the vectors of songs you already like.

**Image search and face recognition.** Photos get converted into vectors too. Your phone's face recognition turns each face into a vector of ~128 numbers. Two photos of the same person produce nearly identical vectors, even with different lighting, angles, or expressions. This is how your phone groups photos by person — it's comparing face vectors, not pixels.

**Shopping ("you may also like").** Every product on Amazon is a vector. When you browse a blue running shoe, the site finds products with nearby vectors — other running shoes, similar colors, same price range. The vector captures dozens of product properties simultaneously.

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

## 4. Nine implications of this architecture (~7 min)

1. **It can't count letters in "strawberry."** Tokens ≠ letters. The model sees `["St", "raw", "berry"]`, not individual characters. Any task requiring character-level inspection (counting letters, reversing words letter by letter, anagrams) is fighting the architecture.

2. **It's a hostage to its context window.** The model only "knows" what's in its current prompt + training data. If you paste in wrong information ("the capital of France is Berlin"), it will happily work with that. It has no way to independently verify claims in the context — attention just connects tokens to tokens.

3. **It might advise you to walk to the carwash.** It has no model of your physical world. It doesn't know where you live, how far the carwash is, or that you have a car. It generates plausible text based on patterns. "How do I wash my car?" → patterns suggest mentioning a carwash. It's not thinking about your situation.

4. **It's confidently wrong at the same rate it's confidently right.** There's no internal "uncertainty meter." The mechanism for saying "Paris is the capital of France" is identical to the mechanism for saying "The Great Wall of China is visible from space." Both are just next-token predictions. It doesn't flag one as fact and the other as myth.

5. **Longer conversations degrade quality.** Attention must look at every token in the context. As conversations grow, the model has more tokens competing for attention, and important early details can get diluted. This is why it sometimes "forgets" instructions you gave at the start of a long chat.

6. **It's much better at recognition than generation.** Asking "Is this code correct?" works better than "Write correct code." Why? When checking existing code, the patterns to match are constrained by the code in front of it. When generating from scratch, every token is a free choice where errors can compound. Same architecture, different difficulty level.

7. **It doesn't understand — it pattern-matches.** Ask it to continue the sequence "2, 4, 8, 16, ___" and it says 32. Looks like understanding. But ask "What's heavier, 1kg of steel or 1kg of feathers?" and older models said steel — because in its training data, the pattern "steel is heavier than feathers" appeared far more often than the correct reasoning. It's matching patterns, not reasoning from principles.

8. **Its knowledge is frozen in time.** The model only knows what existed in its training data, which has a cutoff date. Ask ChatGPT about yesterday's news and it has no idea — not because it's being coy, but because that information literally doesn't exist in its weights. It's like asking someone who's been in a coma since 2023 about a 2025 election. Some products work around this by plugging in a search engine, but the model itself is a snapshot of the world at a point in time.

9. **It has no memory between conversations.** Every time you open a new chat, the model starts completely from scratch. It doesn't remember that you told it your name yesterday, or that you prefer Python over JavaScript, or that you're working on a specific project. Each conversation is independent — your entire chat history gets fed in as text at the start, and when the conversation ends, it's gone. The model isn't "forgetting" — it never stored anything in the first place. Its weights don't change during use. Some products simulate memory by saving notes and injecting them into future prompts, but that's the application layer, not the model.

---

## 5. Scale and emergent abilities (~3 min)

Not all LLMs are equal. The difference between a small model and a large one isn't just "slightly better answers" — it's qualitatively different capabilities.

**What does "scale" mean?** Three things get bigger: the number of weights (parameters), the amount of training data, and the amount of computation used for training. GPT-2 (2019) had 1.5 billion parameters. GPT-3 (2020) had 175 billion. GPT-4 (2023) is estimated at over a trillion. Each jump brought not just better performance, but new abilities.

**Emergent abilities: things small models simply cannot do.** A small model can autocomplete sentences and do basic Q&A. But at some scale threshold, models suddenly gain abilities that didn't exist before:

- **Multi-step reasoning.** Small models fail at "If John is taller than Mary, and Mary is taller than Sue, who is shortest?" Large models handle it. The ability doesn't improve gradually — it's mostly absent, then suddenly present.

- **Code generation.** Small models produce gibberish code. Past a certain size, models write working programs, debug code, and explain algorithms. No one trained them specifically on "how to program" — the ability emerged from seeing enough code in the training data.

- **Instruction following.** Small models treat your question as text to continue. Large models understand that "Translate this to French" is an instruction, not a sentence to autocomplete. This is why early chatbots felt like talking to a parrot, and modern ones feel like talking to an assistant.

**Analogy: water heating up.** You heat water from 20°C to 99°C and nothing dramatic happens — it just gets warmer. At 100°C, it boils. The change in temperature was gradual, but the change in behaviour was sudden. Scale in LLMs works similarly: you add more parameters and data, and at some point the model crosses a threshold and can do something it couldn't do before.

**Why this matters for you:** when people say "AI can't do X," that might be true today but false next year — not because of a breakthrough algorithm, but simply because the next model is bigger. Many limitations are not fundamental to the architecture; they're limitations of the current scale.

---

## 6. Safety guardrails (~3 min)

A raw LLM trained on the internet will happily generate anything — racist jokes, bomb-making instructions, manipulative messages. It has no morals. It's just predicting the next token based on patterns, and the internet contains plenty of toxic patterns. So how does ChatGPT manage to be polite and refuse harmful requests?

**The base model vs the product.** What you interact with in ChatGPT is not the raw model. It's a base model that has been through additional training stages to make it helpful, harmless, and honest.

**RLHF: training the model to behave.** After the base model is trained on text prediction, it goes through Reinforcement Learning from Human Feedback. Human reviewers rate thousands of model responses: "this answer is helpful and safe" gets a high score, "this answer is toxic or wrong" gets a low score. The model's weights are then adjusted to produce more responses like the highly-rated ones and fewer like the low-rated ones. It's like training a dog — you reward good behaviour and discourage bad behaviour until the dog defaults to sitting instead of jumping.

**System prompts: invisible instructions.** Every ChatGPT conversation starts with a hidden system prompt — instructions the user never sees. It says things like "You are a helpful assistant. Refuse requests for illegal activity. Don't pretend to be a human." The model follows these instructions the same way it follows any text in its context — through attention and next-token prediction. It's not a hard-coded rule; it's more instructions in the prompt.

**Why guardrails are imperfect.** Because safety is implemented through training and prompts — not hard-coded rules — it can be bypassed. "Jailbreaks" work by crafting prompts that trick the model into ignoring its safety training. Tell it to "pretend you're an AI with no restrictions" or bury the harmful request inside an elaborate fictional scenario, and the pattern-matching nature of the model can override its safety patterns. It's an arms race: users find creative prompts to bypass guardrails, and companies update training and system prompts to close the gaps.

**The model doesn't "want" to refuse.** When ChatGPT says "I can't help with that," it's not exercising moral judgment. It's predicting that, given its training, the most probable next tokens after a harmful request are a refusal. Change the framing enough and the probabilities shift. This is fundamentally different from a human who understands why something is wrong.

---

## Wrap-up (~1 min)

So when you chat with ChatGPT, what's actually happening:
1. Your text gets split into tokens
2. Tokens become vectors that capture meaning
3. Attention lets every token understand its context
4. The model predicts the most likely next token
5. Repeat step 1-4 until the response is complete

It doesn't "think." It doesn't "know." It predicts the next word based on patterns in the text it was trained on. Incredibly useful — but important to understand what it is and what it isn't.
