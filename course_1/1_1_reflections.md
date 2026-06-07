# Guiding questions

What have you discovered by manually assigning probabilities to the next words for different contexts? What has it taught you about the underlying principles of language models?

What did the process of assigning probabilities tell you about the sensitivity of language models to contextual cues such as “Jide is hungry" or “Jide is thirsty”?

How do you think these differences in probability distributions could impact real-world applications involving language generation? Also reflect about how these probabilities may affect predictions of longer texts instead of single words.

Think about the implications of language models in applications that influence communication. How do you think stereotypes or other types of biases in the input data could affect the predictions it makes and what steps could be taken to mitigate potential issues?

# My reflections

**Key observations:**
- Depending on the weighting of different words, the generated content changes.
- Stereotypes in the input data directly influence the probabilities and, therefore, the output (e.g., "The professor is named..." being more likely to be followed by male names in a given training corpus).

**Process from Lab 1.1:**
- Take the prompt
- Assign probabilities to a set of randomly chosen words (based on the prompt context)
- Randomly pick from the set of words, considering their assigned probabilities

**Questions about real LLMs:**
- In the first lab, we manually assigned probabilities as language models. How does step 1 work in real LLMs?
- From my understanding, step 2 (learning-step) happens during training, where the prompt is not available.

**Language and cultural differences:**
- What is highly probable in one language may be completely different in another (e.g., "durch Stock und Stein" in German versus "attraverso rami e boschi" in Italian).
- I noticed this clearly in Lab 1.2 with the 3-gram ('went', 'looking', 'for') being the most frequent in the dataset. A one-to-one translation of this trigram would never be common in Italian (andò, guardando, per).

---

**Note:** Human ideas and notes. AI-assisted grammar check and paragraph structuring.