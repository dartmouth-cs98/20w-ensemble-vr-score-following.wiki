## Hierarchical Hidden Markov Model Representation

_As stated previously, the techniques used here are largely a reimplementation of the papers cited in the README. For a more strict and formal definition of the model, please check out those papers_

For any given musical score, we divide the score into a sequence of musical events. [[1]](https://arxiv.org/pdf/1512.07748.pdf) splits up scores into individual notes with self-loop transitions whereas [[3]](http://arxiv.org/abs/1803.09033) splits up scores into beats and represents longer notes with more states. I found more success with the latter representation when it came to varying lengths of notes. Granted, this does mean that there are more states that need to be processed which in turn increases computation costs.

### The Different Layers

Below is a simple diagram representing the different layers of the hhmm.

![Hierarchical Hidden Markov Model](https://i.imgur.com/r7FkNTy.png)

### Emission Probabilities

At a given bottom state, there is some probability of observing some pitch. This is given to us through the audio preprocessing step as a 12-dimensional column vector. Just a reminder that the "12" comes from the fact that we normalize the Constant Q transform, eliminating octave differences and only consider the 12 pitches in an octave. We make the assumption that the normalized CQTs follow a 12-dimensional normal distribution.

Therefore, for each pitch, the emission probability for a bottom state is equal to the sum of the probability that 
