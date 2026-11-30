# Summary

The picture and the walkthrough are in the [notes](notes.md). The paper is [Why Does Surprisal From Larger Transformer-Based Language Models Provide a Poorer Fit to Human Reading Times?](https://arxiv.org/abs/2302.13089).

What follows is a point-by-point account of that paper, by Byung-Doh Oh and William Schuler (TACL 2023).

## What the paper is about

- Bigger Transformers predict the next word better.
- That does not make them better models of how long people take to read a word.
- Across GPT-2, GPT-Neo, and OPT, the smaller models fit human reading times better than the larger ones in the same family.
- The question is why.

## Three scores they keep apart

- **Surprisal** is how unexpected one word is in its context. A predictable word has low surprisal. An unexpected word has high surprisal. In bits, it is \(-\log_2 p(\text{word} \mid \text{context})\).
- **Perplexity** is how confused the model is on a whole text. Lower perplexity means better next-word prediction.
- **Reading time** is how long a person takes on a word. Self-paced reading records a button press. Eye tracking records how long the eyes stay.

Next-word accuracy and fit to reading time are different scores. This paper is about the second one.

## What earlier work had found

- A common hope was that a better language model would also be a better model of human difficulty.
- Oh et al. (2022) found the opposite inside GPT-2: larger models, lower perplexity, worse fit to reading times.
- This paper checks whether that shows up in other Transformer families, and where the fit goes wrong.

## What they compared

Three families, each with several sizes, from millions of parameters up to billions:

- GPT-2
- GPT-Neo
- OPT

Two existing human datasets, same texts given to every model:

- **Natural Stories.** About 181 people, 10 English stories, self-paced reading times per word. The stories include unusual and grammatically hard sentences.
- **Dundee.** 10 people, 67 newspaper editorials, eye tracking. They use measures of how long the eyes stay on a word.

## What they measured

1. Each model assigns a surprisal to each word.
2. A regression predicts human reading time from the usual controls (word length, position in the sentence) plus that surprisal.
3. They ask how much the surprisal term improves the fit, over the controls alone.
4. They plot that gain against the model’s perplexity.

Figure 1 in the paper is that plot. It is not the Speaker Deck figure from Kuribayashi’s talk on cognitive implausibility. That talk is a related idea and a different paper.

The pattern in their Figure 1: as perplexity goes up, surprisal explains more of the reading times. The less accurate models are the better models of the human times. The same shape appears on both datasets and in all three families.

## Where the large models miss

They look at residual error: predicted reading time minus the time people actually took.

**Underprediction** (the model says people will be faster than they are), mostly on nouns, adjectives, and named entities:

- A large model has seen “Elvis Presley” many times, so “Presley” gets very low surprisal.
- Readers still take time on the name.
- The regression, fed that too-small surprisal, underestimates the reading time.
- The same gap shows up on ordinary nouns and adjectives. The large model treats them as more predictable than the reading times say they are.

**Overprediction** (the model says people will be slower than they are), on some function words such as modals and conjunctions:

- Large models assign small surprisal to a lot of words, so the spread of surprisal shrinks.
- The regression compensates with a steeper weight on surprisal.
- That steep weight pushes predicted times for some short function words above the times people actually take.

Those two misses, in opposite directions, are why the large model’s overall fit is worse.

## What they think is going on

- Larger models can memorize sequences from training data. After “Elvis,” “Presley” is almost certain for the model.
- Human readers do not have that same store of sequences, so their difficulty does not drop as far.
- The paper treats memorization as the likely reason the model’s expectations pull away from human expectations. It is an account of the pattern, not a separate memorization experiment.

## What to take away

- Lower perplexity does not mean a better model of reading.
- The damage is concentrated: too little predicted difficulty on nouns, adjectives, and names, and too much on some function words once the regression reweights surprisal.
- For a study of human reading, a smaller model in the same family can be the better choice.
