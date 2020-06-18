## Hierarchical Hidden Markov Model Representation

_As stated previously, the techniques used here are largely a reimplementation of the papers cited in the README. For a more strict and formal definition of the model, please check out those papers_

For any given musical score, we divide the score into a sequence of musical events. [[1]](https://arxiv.org/pdf/1512.07748.pdf) splits up scores into individual notes with self-loop transitions whereas [[3]](http://arxiv.org/abs/1803.09033) splits up scores into beats and represents longer notes with more states. I found more success with the latter representation when it came to varying lengths of notes. Granted, this does mean that there are more states that need to be processed which in turn increases computation costs.

### The Different Layers

Below is a simple diagram representing the different layers of the hhmm.

![Hierarchical Hidden Markov Model](https://i.imgur.com/r7FkNTy.png)

### Emission Probabilities

At a given bottom state, there is some probability of observing some pitch. This is given to us through the audio preprocessing step as a 12-dimensional column vector. Just a reminder that the "12" comes from the fact that we normalize the Constant Q transform, eliminating octave differences and only consider the 12 pitches in an octave. We make the assumption that the normalized CQTs follow a 12-dimensional normal distribution.

Intuitively, for each possible pitch in the 12 pitches in an octave, the emission probability for a state is equal to the sum of the probability that the pitch observed is _k_, times a weight, _w_ indicating the likelihood that _k_ should be observed at this state. 

More formally, we have 

![img](https://latex.codecogs.com/gif.latex?b^i_0(y_t)&space;=&space;\sum_{k&space;\in&space;\mathcal{K}}&space;w^i_{k,0}&space;\mathcal{N}(y_t&space;|&space;\mu_k,&space;\Sigma_k))

where 
* __yt__ is the observed audio feature
* __mu__ and __sigma__ are pre-computed mean and covariance vector/matrices for pitch k
* __w__ is a value in [0, 1] indicating the likelihood that pitch _k_ should be observed at this state
    * i.e. the pitch that's notated in the score at this time, as well as possible other pitch errors that might occur such as intonation mistakes.
