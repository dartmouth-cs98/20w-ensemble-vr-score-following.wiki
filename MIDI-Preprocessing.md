## MIDI files

In this project I chose to use `MIDI` files as the preferred choice for accepting musical score input. A MIDI file (Musical Instrument Digital Interface) is a very simple and bare bones file format that describes how sound should be produced. Unlike `MP3` or `WAV` files, MIDI files don't actually contain any audio data. MIDI files only explain when to play a note, what note to play, and how loud each note should be. 

Because of its simple note-on note-off format, it is very easy to parse the information I need to build a score. 

The goal of the MIDI preprocessing step is to build a `Score` object, which provides the model with information on how a piece is supposed to g i.e. what notes should be expected from the player, and what notes the accompaniment should play at a given time. Most of this process happens in the [MidiClient](https://github.com/dartmouth-cs98/20w-ensemble-vr-score-following/blob/master/src/interface/midi.py) and [ScoreBuilder](https://github.com/dartmouth-cs98/20w-ensemble-vr-score-following/blob/master/src/music/score.py) objects

## Object Representation

### Score

The final Score object is primarily a list of `Note` objects, defined below. It holds information about the different parts (solo and accompaniment), tempo, and how granularly the piece is subdivided. 

As a reminder from the position estimation section, I chose to follow the representation defined in [Rao 2018](http://arxiv.org/abs/1803.09033) where note duration is represented by multiple states rather than computing self-loop probabilities. So for example, a quarter note from the real-life score might get subdivided into four sixteenth notes, so in the Score object, that quarter note would be represented by four sixteenth `Note` objects. 

The `ScoreBuilder` object handles the following operations

* Subdividing the notes returned by the `MidiClient`
* Ensuring that all parts have the same length - this means padding the end of a part with rests if the part ends early. 
* Separating the expected solo part from the expected accompaniment parts. 
* Creating a mapping between a subdivided note and the index of the actual note. 
    * This is used to determine observed tempo. More information can be found in the Tempo Estimation section. This way we can easily determine how long a note was expected to be played and compare it against the length we observed. 

### Note

a Note object simply contains information about pitch and duration, as well as if this note is the start / end of a note.

Pitch is defined as an enum as follows

```python
class Pitch(Enum):
    REST = -1
    C = 0
    C_SHARP_D_FLAT = 1
    D = 2
    D_SHARP_E_FLAT = 3
    E = 4
    F = 5
    F_SHARP_G_FLAT = 6
    G = 7
    G_SHARP_A_FLAT = 8
    A = 9
    A_SHARP_B_FLAT = 10
    B = 11
```

The numbers (with the exception of REST), correspond to the indices of that note in the chroma vector returned by the audio preprocessing step. Please take a look at the audio preprocessing step for more information about that.

Duration is defined as follows. The duration object simply contains one integer representing how long a note should last relative to the subdivision length. 

```python
class Duration:
    # Sixteenth = 0.25
    # Eighth = 0.5
    # Quarter = 1
    # Dotted_Quarter = 1.5
    # Half = 2
    # Dotted_Half = 3
    # Whole = 4

    def __init__(self, duration):
        self.value = float(duration)

    def __str__(self):
        return "<{0}>".format(self.value)

    def __repr__(self):
        return self.__str__()
```

Note that the values defined in the commented section are mostly for human readability convenience purposes as any number could technically work.


## Reading in MIDI Files

Actually reading in the MIDI files is fairly straightforward as there exist open source libraries `music21` and `pretty_midi` which simplify much of the string parsing hassle involved. After, all that happens when parsing the midi file is that we loop through the file, and for each note that we encounter, append the appropriate pitch/duration `Note` object to a list and return it. 

