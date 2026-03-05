We use LLMs daily. We see discussions about them daily. We hear stories of LLMs creating their own religion or launching nukes. But do we understand which of these assumptions are ungrounded and which are? After this talk you'll be more informed than 99% of other people who discuss LLMs.

ChatGPT. It's become a part of our daily lives.

I'll lead you through programming, neural networks, machine learning and up to LLMs.

---

Classical programming is giving instructions to a computer which it will execute. Rules (code) + Data (input) = Answer (output).

Think of a robot which can only go straight and turn. Give it instructions: "go straight, turn right, go straight, go straight, turn left, go straight." This is classical programming. The number of operations a CPU can make in a second is billions. 32 years is about 1 billion seconds. Works great on a set of "fixed" problems, like single-word translation.

---

There is a set of problems which aren't easily solved with classical programming, like recognising text or the contents of an image.

A creative solution is to get answers indirectly. Inspired by neurons in the brain: a bunch of similar "guys" which are interconnected, and their network transforms one set of signals into another. Create a program which mimics neurons: many many connections, a way to control (weights) how they pass signals between them. Then give it many examples of what data should produce what answer, and adjust these weights until the output matches what's expected.

If we wanted to solve tic-tac-toe with ML we would:

Create an input layer:
[1,
 0,
 0,
 1,
 -1,
 0,
 0,
 -1,
 0]

Some number of hidden layers. Output layer same shape as input.

Training: give input, compare with desired output, adjust weights. Rinse and repeat until output is close to 99% matching the training data.

---

Neural network
