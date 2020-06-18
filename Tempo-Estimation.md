## Kalman Filters





## Note Lengths

The self-transition probability a^i_{0,0} describes the expected duration of the corresponding event. This follows a geometric distribution, and as explained in the paper, 

![duration](https://latex.codecogs.com/gif.latex?\sum_{k=1}^{\infty}&space;k(a_{0,0}^i)^{k-1}(1&space;-&space;a_{0,0}^i)&space;=&space;\frac{1}{1&space;-&space;a_{0,0}^i})

This makes sense since we essentially have a Bernoulli trial of either staying at the same state or leaving.

Therefore to modify the tempo of the piece, we can use this to help modify our self-loop probabilities to help achieve the desired number of events we spend at a note.

**Note: I'm sure that there's a better way to do this, but what I'm about to discuss is rather hacky, but hey, it works.**
For quite a while I was stuck on this problem of how to determine this self-loop probability. We want to find, given a desired tempo marking in beats per minute, what should the self-loop probabilities be? Since we split up each state to be of equal tempo value, all of the self-loop probabilities should be the same. 

The result of figuring out this problem is in [calculations.py](https://github.com/dartmouth-cs98/20w-ensemble-vr-score-following/blob/master/src/utils/calculations.py). More specifically, these two functions.

```python
    @staticmethod
    def fpb_to_tempo(y, a, b, c, d):
        """
        Given how many frames a beat is supposed to last, returns approximate tempo for system.
        :param y: how many frames a beat is supposed to last
        :param a:
        :param b:
        :param c:
        :param d:
        :return:
        """
        return (np.log((y - d) / a) / (-c)) + b

    def bpm_to_prob(self, desired_bpm, beat_value, recording_speed=1140, learned_recording_speed=570):
        desired_fpb = recording_speed / desired_bpm * beat_value
        system_tempo = MathHelper.fpb_to_tempo(desired_fpb, *self.args)
        return 1 - (system_tempo / learned_recording_speed)
```

Empirically, we can determine how many frames per minute we are recording at, and for a given tempo, we want to be able to have a note last a certain number of frames. However, for some reason, I couldn't figure out why putting in the tempo that I desired would result in the note lasting a completely unexpected number of frames.

I did an experiment and plotted the number of frames a note would last for for certain tempos using the system I had implemented at the time. (Shown below)

![exponential function plot](https://i.imgur.com/OftUOBg.png)

If you look closely, the staggered blue line very closely resembles an exponential distribution, and so I fit an exponential function onto the generated points (orange line). By fitting the curve of score notated tempo to observed beat duration, we have a function that given a tempo, outputs the frames per beat that will actually occur in the system. It comes in the form

![exp func](https://latex.codecogs.com/gif.latex?f(x)&space;=&space;ae^{-c(x-b)}&space;&plus;&space;d)

If we take the inverse of this function, we have a function that, given how many frames a beat is supposed to last, returns an approximation for the tempo for the system. i.e. the tempo that we will use in the note duration calculation.

![inverse](https://latex.codecogs.com/gif.latex?x&space;=&space;\frac{ln(\frac{y-d}{a})}{-c}&space;&plus;&space;b)

Once we have this, we can simply calculate the correct self-loop probability that will make a beat last the desired number of frames.

![self-loop calc](https://latex.codecogs.com/gif.latex?a^i_{0,0}&space;=&space;1&space;-&space;\frac{SystemTempo}{RecordingSpeed})

_This was done in a [Jupyter Notebook](https://github.com/dartmouth-cs98/20w-ensemble-vr-score-following/blob/b768813fab85beaff358b8647ea781cf50b78d68/src/scripts/fit_curve.ipynb) that was later deleted from the repo_
