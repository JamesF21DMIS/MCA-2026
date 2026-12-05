## Week 4: music21 analysis

[Week 1](README.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)


Firstly, I exported my transcription of Farewell to Whisky from MuseScore as a MIDI file, and then ran it through jSymbolic with the following boxes ticked: Range, Mean Pitch, Most Common Pitch Class, Last Pitch, and Most Common Rhythmic Value

[jSymbolic feature values (CSV)](data/jsymbolic-features.csv.csv)

Secondly I followed the music21 instructions and managed to extract a piano roll, pitch histogram, and a scatter plot of pitches:

![Piano roll of Farewell to Whisky](data/piano-roll.png)
![Pitch histogram of Farewell to Whisky](data/pitch-histogram.png)
![Scatter plot (pitches) of Farewell to Whisky](data/Scatterplot.png)

### Reflection:

Using jSymbolic and music21, I analysed my transcription and the results showed B♭ as the most common pitch class, however the histogram showed D5 as the most frequent single note which suggests that the two tools measure slightly different things. Values were also misleading in certain aspects, for example the mean pitch of C# doesn't appear in the excerpt. 
