# Notes

## Co-occurence and conditional probability
- By statistically analyzing which words frequently appear together or in similar contexts, like "jollof rice", a model can calculate the likelihood of them co-occurring.
- The probability of the next word, given a previous one, can be expressed as a conditional probability $P(next word|previous word)$. Source: (Probability)[https://www.probabilitycourse.com/chapter1/1_4_0_conditional_probability.php]. 

## N-grams
An n-gram is a sequence of n words that appear together in text. By counting how often different n-grams occur in large amounts of text, you can build a simple yet effective way to capture patterns of language.
### Examples
#### First
This can be split up into n-grams of different lengths:

![N-grams illustration](assets/n-grams.png)
#### Second
If "New York City" appears 300 times in your dataset (with 500 times New York), when you have "New York York" you can predict that "City" is more likely to follow the bigram "New York" and assume that the extra York is probably a typo. Formally

$$P(\text{City} \mid \text{New York}) = \frac{\text{Count(New York City)}}{\text{Count(New York)}} = \frac{300}{500} = 0.6$$

$$P(\text{York} \mid \text{New York}) = \frac{\text{Count(New York York)}}{\text{Count(New York)}} = \frac{1}{500} = 0.002$$

## Tokenization
(Def) Space tokenizer: creates a token every time ther is a space. Naive approach and of course produces differnt tokens depending on punctuation.

# Reflections
Motivation for pulling the lever: Sacrificting one for five by the school of Utilitarism (The morally right action is the one that produces the greatest amount of good for the greatest number.)

Motivation for not pulling the lever: The action of actively pulling the lever is morally wrong by the school of dentology

My reflection on the last: even not taking action is an action and therefore morally as wrong (because the result is killing people) as taking action.
