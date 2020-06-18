# EnsembleVR Score Following

Welcome to the documentation for the score-Following component of **EnsembleVR**. EnsembleVR is a virtual reality application built using `Unity3D` for the Oculus Quest. To learn more about the Unity3D portion of the application, please check out the other repo [here](https://github.com/dartmouth-cs98/20w-ensemble)

![concert hall](https://i.imgur.com/0i7x2Tn.png)

One issue that most, if not all, musicians face is the fact that performing in front of a live audience on-stage is a completely different experience compared to practicing alone in ones own room. Additionally, for musicians whose performances often include accompaniment and or involve other musicians, it's often difficult or sometimes even impossible to have the opportunity to play with the full accompaniment. For example, many classical concertos involve a complete orchestra. For the average casual musician, one might never have the chance to play a solo alongside a professional orchestra. Of course, one could simply play a recording of the accompaniment part and play along to that, but this is no where near as satisfying as playing alongside a live orchestra which speeds up, slows down, and follows your expressive interpretations/nuances.

The goal of this project is to attempt to simulate, as realistically as possible, the experience of _performing_. This repo/wiki is primarily focused on answering the question:

**How do we generate musical accompaniment in real-time according to a player's musical interpretations?**

The system, at minimum, must be able to play accompaniment while adhering to the following.
1. Speed up and slow down according to a player's tempo
2. Handle intonation/pitch errors 
3. If a player skips or repeats a section, the system must be able to quickly determine the player's new location in the score.