# System Design

![EnsembleVR System Design](https://i.imgur.com/JpPVu62.png)

The design of the entire system is fairly straightforward. If we take a look at the diagram above, we can see that there are three main steps. 

1. Preprocessing
2. Model/Computation
3. Generate accompaniment and send to headset

I will now talk briefly about what is going on in each of these steps. More in-depth implementation details for each section will be discussed in their own respective wiki pages.

### Preprocessing

As the process begins, we preprocess a `Musical Instrument Digital Interface` file, or `MIDI` for short. This format was chosen because of its extremely simple note on, note off format which makes it very computer-readable and easy to modify. After reading in a `MIDI` file, we generate a `Score` object which contains information regarding the solo and accompaniment parts. This is then fed into the main model.

We also need to do a similar thing and turn the incoming audio into an easily understood format. Details about this step will be discussed further in the audio page of this wiki.

### Model

This is where the bulk of the action and computation takes place. Given the incoming processed audio and score, the goal of this piece is to determine the player's current location in the score. Here is where we compute the pitch of the incoming audio, and given the previous states (location in the score) that the player was in, we determine which state the player is most likely in now. 

### Generating Accompaniment and Notifying Headset

Once we've made a prediction as to where the player is, using the score, we can determine what notes the accompaniment should play and send that information to the headset. We decided that WebSockets would be the most appropriate as it fast and lightweight. Websockets also easily allow for multiple clients, if we ever decide to add a multiplayer feature to this app.

Once we've told what notes the accompaniment needs to play, the headset then plays those notes. Alternatively we could have the laptop simply play the notes, and this would be faster, but Unity3D handles a lot of sound-physics computations which allows us to generate more immersive audio.