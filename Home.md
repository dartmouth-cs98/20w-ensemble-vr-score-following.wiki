# EnsembleVR Score Following

Welcome to the documentation for the score-Following component of **EnsembleVR**. EnsembleVR is a virtual reality application built using `Unity3D` for the Oculus Quest. To learn more about the Unity3D portion of the application, please check out the other repo [here](https://github.com/dartmouth-cs98/20w-ensemble) 

For a audio demo of the system, please check out https://youtu.be/3eWoDHK_FbM

![concert hall](https://i.imgur.com/0i7x2Tn.png)

Performing in front of a live audience on-stage is completely different from practicing alone in your own home. For music that requires accompaniment / other musicians, it's often difficult to play with the full accompaniment. For example, unless you're a famous musician, an average casual musician would never have the chance to solo with a live, full orchestra. You could play along to a recording, but that's not nearly as satisfying as playing with a live orchestra that adapts to you.

The goal of this project is to attempt to simulate, as realistically as possible, the experience of _performing_. This repo/wiki is primarily focused on answering the question:

**How do we generate musical accompaniment in real-time according to a player's musical interpretations?**

The system, at minimum, must be able to play accompaniment while adhering to the following.
1. Speed up and slow down according to a player's tempo
2. Handle intonation/pitch errors 
3. If a player skips or repeats a section, the system must be able to quickly determine the player's new location in the score.