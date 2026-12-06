# Week 10: Audio similarity & transcription

[Week 1](README.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)

### Task 1: Similarity

I used the Week 10 similarity notebook and replaced the three country tracks with my three week 9 chromagraph CSVs. My tracks were renamed to fit the notebook's file naming and thus ensure the code ran as usual.

![Chroma similarity matrix](data/similarity_matrix.png)

In the similarity matrix above, tracks 0-3 are classical, 4-6 are rock, and 7-9 are my 3 chosen tracks under the theme of traditional Scottish music. From this we can see that my tracks are all fairly close to eachother, whilst also being close to the classical tracks, yet ultimately being far from rock.

[Similarity notebook](data/week10similarity_20191125a.ipynb)


### Task 2: Transcription

Original Score:

![Original score of Farewell to Whisky](data/FarewelltoWhiskyMuseScore.png)

Automatic Transcription from Sonic Visualiser:

![Automatic transcription of Farewell to Whisky](data/FarewellToWhiskyTranscribed.png)

Comparing my original transcription of Farewell to Whisky with that of the automatic transcription from Sonic Visualiser was quite a shock because the result was so vastly inaccurate. One of those most obvious changes that had occurred was the key. My original is in B-flat major, but the transcription had then been changed, being given three sharps instead. Additionally lots of chords had been input where instead there should only be one note at a time. Furthermore, its clear that Sonic Visualiser had gotten very confused due to detecting notes stacked on top of eachother. Another thing i noticed was that the title, composer, and instrument have all disappeared. 

### Reflection: 

This week reinforced to me how information can be lost when music gets converted, and the automatic transcription from Sonic Visualiser furthers this idea through the ways in which the material was so greatly skewed. Linking back to previous ideas of building up a music archive, I think its important to keep a primary copy of original scores and metadata so that it doesn't get confused with other copies that can be messed up by transcription errors.


