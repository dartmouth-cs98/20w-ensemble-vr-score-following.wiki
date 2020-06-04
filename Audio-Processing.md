## Audio Preprocessing

In this component, the goal is to be able to record audio and return a nice representation of the music being played so that we can feed it into the position estimation component. 

One of the things that gives an instrument it's unique sound is the combination of overtones that it generates. Overtones are frequencies greater than the fundamental frequency of a sound, and almost all musical instruments produce some combination of overtones when playing a note. This means that when recording through a microphone, the signal that gets picked up is completely different for two instruments even if we play the same note. 

We begin by taking a `Constant Q-Transform`, and then turning it into a `chroma vector`. This ultimately gives us, at each frame, a 12-dimensional feature vector that tells us how much of each pitch class _(C, C#, D,..., A#, B)_ is present in the signal. 

<img src="https://imgur.com/jGEKDyM.png" alt="drawing" width="700"/>

### Constant Q-Transform

The _[Constant Q-Transform](http://academics.wellesley.edu/Physics/brown/pubs/cq1stPaper.pdf)_ (CQT) is a variation of the Fast Fourier Transform (FFT). Even though it is more computationally expensive to calculate, the CQT does provide several nice benefits over the FFT when it comes to musical data. 

The output of a CQT is amplitude/phase versus log frequency. Therefore, compared the the FFT, we do not have to split into many bins to cover the same range effectively. Human hearing approximately covers 10 octaves (20 - 20,000Hz), So reducing the size of the output makes things a lot easier.

### Chroma Vector

A Chroma Vector is a 12-dimensional feature vector where each element corresponds to how much of each note in the octave is present in the signal. In [[Nakamura 2015](https://arxiv.org/pdf/1512.07748.pdf)], the paper for which most of the position estimation techniques are from, the authors do not convert the output of the CQT into a chroma vector. They consider the entire range of pitches on a standard piano, A0 to C8. However, in [[Rao 2018]](https://arxiv.org/pdf/1803.09033.pdf), they only consider the 12 pitches in an octave. 

Ultimately, we decided to take into account only the 12 pitch classes. This does mean that we forgo potentially valuable information about what pitch is played, leading to ambiguity when predicting score position. However, by reducing the number of pitches that we need to consider, this greatly reduces the computation needed at each frame. Additionally, this also helps with mitigating some of the differences between overtones/different instruments. 
