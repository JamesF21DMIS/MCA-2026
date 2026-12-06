# Week 4: Computational analytics of notated music

[Week 1](README.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)


Firstly, I exported my transcription of Farewell to Whisky from MuseScore as a MIDI file, and then ran it through jSymbolic with the following boxes ticked: Range, Mean Pitch, Most Common Pitch Class, Last Pitch, and Most Common Rhythmic Value

[jSymbolic feature values (CSV)](data/jsymbolic-features.csv.csv)

Range: 24
Mean Pitch: 73
Most Common Pitch Class: 10
Last Pitch: 77
Most Common Rhythmic Value: 0.25

Secondly I followed the music21 instructions and managed to extract a piano roll, pitch histogram, and a scatter plot of pitches:

![Piano roll of Farewell to Whisky](data/piano-roll.png)
![Pitch histogram of Farewell to Whisky](data/pitch-histogram.png)
![Scatter plot (pitches) of Farewell to Whisky](data/Scatterplot.png)

### Reflection:

Using both jSymbolic and music21, I analysed my transcription and the results varied. jSymbolic showed a numerical value of 10 for the most common pitch class (key), which I was then able to work out into a B♭ using the jSymbolic manual, however the music21 histogram showed D5 as the most frequent single note which suggests that the two tools measure slightly different things.

### Sources:

jSymbolic Manual: https://jmir.sourceforge.net/manuals/jSymbolic_manual/home.html

