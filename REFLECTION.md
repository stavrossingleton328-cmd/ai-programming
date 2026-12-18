Question 1: The Black Box, Opened
In Lab 2, you built a Campus Resource Assistant where Gemini decided when to call a tool. At the time, that decision was a black box. Now you've built the internals of a language model yourself.
Explain, in your own words, what was actually happening inside Gemini when it decided to call get_campus_resource_info. Which parts of the model you just built correspond to which parts of that decision-making process? Be specific about tokens, embeddings, attention, and next-token prediction.

Question 2: From One Dataset to Another
The lerabyte video trained on Grimm's Fairy Tales. You trained on Tiny Shakespeare. The code transferred; the results differed.
What does this teach you about the difference between understanding a principle and memorizing a procedure? Give one concrete moment from your missions where you had to apply a concept rather than copy a step.

Question 3: AI Code, Revisited
In Lab 4, we discussed SlopCodeBench and the idea that AI-generated code erodes and becomes verbose. You've now worked through seven missions of transformer code, some of which you may have written yourself, or prompted an AI to write.
Reflect on the code quality of what you built. Did you notice any "erosion" or verbosity in the code you worked with? Where would a developer's understanding have caught a problem that a test runner might miss? What does this tell you about the relationship between understanding code and trusting it?

Question 4: The Honest Limitation
Your trained model is not ChatGPT. It can't follow instructions. It can't hold a conversation. It generates Shakespeare-ish text that drifts into nonsense.
Why is it still valuable to build something this small and limited? What did you learn that you could not have learned from using Gemini's API? Be honest. If the answer is "nothing," explain why.
