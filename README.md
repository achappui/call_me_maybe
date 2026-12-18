This project has been created as part
of the 42 curriculum by <achappui>[, <login2>[, <login3>[...]]].


## Description

The goal of this project was to put the reasoning power of a LLM to practical use by allowing it to call functions.


## Instructions

How to run the project:


## Algorithm explanation
For the extractors, every token is considered as character stream. For each new drawn token, we get_state for each letter in order to validate the new sequence in accordance with the last state of the last sequence. An invalid character is considered as the end of the value. If the next char of the sequence doesn't match the state of the previous one, a new token is drawn till it's valid. If no token makes a valid sequence, an error is raised, indicating the vocabulary is trash. The value might be extracted in the middle of a token.

## Deign decisions



## Performance analysis


## Challenges faced
1. Unreliable output from LLM: I needed a reliable way to get what I wanted to from the llm, so how could I know what prompt/preprompt would work best for this given model ?
Solution: use the template provided by QWEN for function calling
2. 

## Testing strategy


## Example usage



Ressources ans where to learn more:
1blue3Brown LLM series
https://www.youtube.com/watch?v=wjZofJX0v4M
Zachary huang pytorch gradient descent explanation
https://www.youtube.com/watch?v=K1ksiPHfgVs
https://huggingface.co/Qwen/Qwen3-0.6B
Qwen template that the model was trained on
https://qwen.readthedocs.io/en/latest/getting_started/concepts.html
Tokenization of GPT2 explained
https://www.youtube.com/@AndrejKarpathy
Json RFC for parsing
https://www.ietf.org/ietf-ftp/rfc/std/std90.txt

How AI was used:

I used claude and chatgpt.
I used ai to ask questions about python, about llm or to generate quick tests, none of my code is ai though.
