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

### Determining Location

Once we know how to determine individual emissions and transitions, we can easily build up the emission and transition matrices for the whole piece. Now, we can use the [forward algorithm](https://en.wikipedia.org/wiki/Forward_algorithm) to determine what is the state that we are most likely on right now given our previous observations.


### Vectorizing and Optimizations

One of the most difficult aspects about this project is the fact that the code must operate in real time, as it's extremely frustrating to play with an accompanist that doesn't come in on time. 

This isn't a time limit backed by research in how fast the human ear can react, but I set a goal for the system to be able to process the previous frame before a new observation comes in. Since I'm recording at around 19-20 frames per second, this comes out to less than 50ms per frame. This I felt was an acceptable tempo that was fast enough to produce real-time accompaniment. 

There were two things that caused my initial implementation to be extremely slow. 
* First and most importantly, I did not vectorize _everything_ I could as I initially thought it was impossible, especially since some of the matrices that we're working with have four dimensions. I overcame this with some fancy neighborhood indexing and preprocessing.
* Second, the heaviest mathematical computation came when evaluating the multivariate normal pdf for emission probability calculations.
    * With a break state, the forward algorithm can compute the current belief state in linear time with respect to the number of events in our score. For any non-toy example score, there might be anywhere from 1000 to 10000 musical events in a score, or even more. So for each additional event, I must calculate the multivariate normal pdf 13 times (12 pitches + silence). Initially, I used scipy's multivariate normal pdf function. However, I found after running a profiler that it was extremely slow. So, I decided to do a reimplementation of the multivariate normal pdf. 

![profiler](https://i.imgur.com/Z74X8m2.png)

```python
 @staticmethod
 def multivariate_norm_pdf(x, mu, det, inv):
     k = x.shape[-1]
     den = np.sqrt((2 * np.pi) ** k * det)
     np.subtract(x, mu, x)
     return np.squeeze(np.exp(-x[..., None, :] @ inv @ x[..., None] / 2)) / den
```
The reason that this is faster is because I get to assume some very nice properties about the covariance matrices as I know that it is diagonal and non-singular. Additionally, I can preprocess the inverses and determinants so I don't have to repeatedly calculate a matrix inverse. This is something that the developers at `scipy` can't assume.



