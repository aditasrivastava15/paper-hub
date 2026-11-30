# Notes

The point-by-point account is in the [summary](summary.md). The paper is [Why Does Surprisal From Larger Transformer-Based Language Models Provide a Poorer Fit to Human Reading Times?](https://arxiv.org/abs/2302.13089), by Byung-Doh Oh and William Schuler (TACL 2023).

A student who has memorized the textbook calls out the answer before anyone else has finished the question. That student is not a good guess of how long the class will take. These notes are about language models that get too sure of the next word, and why that makes them worse at guessing human reading times.

## The one idea that matters

Predicting the next word and predicting how long a person looks at that word are two scores. Past a point, getting better at the first score makes the second score worse. Smaller GPT-2, GPT-Neo, and OPT models fit Natural Stories and Dundee better than the larger models in the same family.

## Picture box

- **The flinch** = surprisal. How surprised you are by this word. “Morning” after “I drink coffee every” is a small flinch. “Elephant” is a big one.
- **The quiz score** = perplexity. How lost the model is on the whole text. A lower score means it guessed more words.
- **The stopwatch** = reading time. Self-paced reading, or how long the eyes stay in Dundee.
- **The leftover** = residual error. Stopwatch minus what the regression predicted.
- **The cheat sheet** = memorization. The big model has seen “Elvis Presley” so often that the second word barely counts as a guess.

Put the pictures together. The flinch is supposed to move with the stopwatch. The big model’s cheat sheet shrinks the flinch on names and other content words, so the leftover says “people were slower than I thought.” The regression then leans harder on whatever flinch is left, and overshoots on short words like “and” and “should.”

## Paper map

1. **The bet that fails.** A better language model should track human difficulty. Inside these three families, it does not.
2. **The models.** GPT-2, GPT-Neo, and OPT, small to large.
3. **The people.** Natural Stories: about 181 readers, 10 stories, time per word. Dundee: 10 readers, 67 editorials, eye tracking.
4. **The test.** Same texts in, surprisal out, regression of reading time on controls plus surprisal. The gain from adding surprisal is the fit they care about.
5. **Figure 1.** Their plot, not the Kuribayashi talk. Higher perplexity, more help from surprisal.
6. **Two leftovers.** Under the real times on nouns, adjectives, and names. Over the real times on some modals and conjunctions.
7. **The suggested cause.** Training-data memory makes some words too predictable for the model and not for the reader.

## One sentence, both models

“Elvis Presley was a famous singer.”

The small model still finds the name fairly surprising, so it expects a longer look. The large model barely flinches, so it expects a short look. Readers do not speed up as much as the large model expects. The small model’s stopwatch is closer.

## What to say in class

Oh and Schuler (2023) show that larger Transformers, with lower perplexity, fit human reading times worse. The miss is too little difficulty on content words and names, and too much on some function words after the regression reweights a flattened surprisal. A model that finishes the sentence is not automatically a model of the reader.
