We use LLMs daily. We see discussions about them daily. We hear stories of LLMs creating own religion or launching nukes. But do we understand which of these assumptions are ungrounded and which are? After this talk you'll be more informed than 99% of other people who discuss llms.

Chatgpt. It's a part 

I'll lead you through programming, neural networks, machnine learning and up to LLMs

---

Classical programming is giving instructions to computer which it will execute. Rules (code) + Data (input) = Answer (output)

Think of a robot which can only go straight and turns. Give it instructions "go straight, turn right, go straigt, go straight, turn left, go straight.". This is classical programming. The number of operations CPU can make in a secons is billions. 32 years is 1 billion seconds. Works great on set of "fixed" data. Like single word translation.

---

There is a set of problems which aren't easily solved with classical programming. Like recognition of the text or contents of the image.

Creative solution is to get answers indirectly. Inspired by the knowledge of neurons: bunch of similar"guys" which are interconnected, and their net transforms one signals into another signals. Create a program which mimic neurons: many many connections, a way to control (weights) how they pass signal between them. Then give it many examples of what data should produce what answer, and adjust these weights till output is of expected shape.

If we wanted to solve tic-tac-toe with ML we would

Create input layer
[1,
 0,
 0,
 1,
 -1,
 0
 0,
 -1,
 0]

Some number of hidden layers. Output layer same as input.

Trining: give input, compare with desires output, "shake" weights. Rinse and repeat till output is close to 99% matching training data.

---




Neural network