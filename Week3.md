# Week 3: Encoding basics for notation

[Week 1](README.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)


[Farewell to Whisky MusicXML](data/FarewelltoWhiskyMuseScore.musicxml)

[Farewell to Whisky Mei](data/FarewelltoWhiskyMuseScore.mei)

### XML Differences:
 
Size: The MusicXML file uses a lot more lines of code than that of the MEI file (1,371 vs 310) this is mainly down to the way that the MEI file stores most details as attributes as one element whereas the Music XML nests them as child elements
 
Layout: One thing that MEI sacrifices compared to the MusicXML file is all of the code relating to MuseScore's own page setup as seen in the 'defaults' section, containing various dimensions and font information

The location of key, time signature and clef: MusicXML puts this information inside the attributes tag, whereas MEI puts them inside scoreDef and staffDef

<iframe src="verovio.html" width="100%" height="900" style="border:1px solid #ccc;"></iframe>


### Reflection:

Firstly I exported my Week 2 transcription of Farewell to Whisky from MuseScore as a MusicXML, then converted it to MEI using Verovio. Then I followed the instructions by uploading my MEI file to the data section of my repository, before appropriately adjusting the Verovio html page and analysing the differences between the two formats. A standout moment was the drastic way in which the conversion cut down on the lines of code used, with MEI being far shorter due to getting rid of MuseScore's own layout code, which made it more code efficient, but meant that the files aren't truly equivalent
