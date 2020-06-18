## Hierarchical Hidden Markov Model Representation

_As stated previously, the techniques used here are largely a reimplementation of the papers cited in the README. For a more strict and formal definition of the model, please check out those papers_

For any given musical score, we divide the score into a sequence of musical events. [[1]](https://arxiv.org/pdf/1512.07748.pdf) splits up scores into individual notes with self-loop transitions whereas [[3]](http://arxiv.org/abs/1803.09033) splits up scores into beats and represents longer notes with more states. I found more success with the latter representation when it came to varying lengths of notes. Granted, this does mean that there are more states that need to be processed which in turn increases computation costs.

Simply put, at every state, there is a probability of hearing a pitch. and for every state, there are probabilities of transitioning to a different state. Therefore, the problem of position estimation comes down to just finding out the most likely sequence of states. This is a pretty big simplification, but that's the main idea. I will now talk in more detail about the individual components.

### The Different Layers

Below is a simple diagram representing the different layers of the hhmm.

![Hierarchical Hidden Markov Model](https://i.imgur.com/r7FkNTy.png)

Let us define a `top state` as the yellow circles and the `bottom states` as the blue circles. The green circle is an additional `break state` which is a simple way to reduce computational complexity. Without it, every top state should be connected to every other top state as there is a probability of transitioning to every other event. This brings our computation from quadratic time down to linear time.

The top states indicate which musical event we're on, and the bottom states indicate what should happen within the musical event of the corresponding bottom state. 

For our use case, we consider the case where there are two bottom states for each top state. The first bottom state corresponds to the pitch that should be observed, and the second bottom state corresponds to a `pause state`. This helps to model the brief moments of silence that may occur between consecutive notes (i.e crossing strings, taking a breath).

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

### Transition Probabilities
![transition probabilities](https://i.imgur.com/hrWa8NH.png)
_Image from [[1]](https://arxiv.org/pdf/1512.07748.pdf)_

The above picture shows the different transition probabilities in the model. Figuring out transition probabilities comes down to basic probability. Starting from a bottom state, the probability of arriving at another bottom state is equal to the product of all the intermediary transitions we need to take i.e. exiting the bottom states, transitioning to the target top state from our current top state, and finally the initial probability (generally 1) of arriving at our target bottom state.


### Vectorizing and Optimizations


