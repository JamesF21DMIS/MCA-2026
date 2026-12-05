## Week 3: Verovio conversion and comparison between .MusicXML vs .Mei

[Week 1](README.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)

Firstly I exported my Week 2 transcription of Farewell to Whisky from MuseScore as a MusicXML, then converted it to MEI using Verovio

[Farewell to Whisky MusicXML](data/FarewelltoWhiskyMuseScore.musicxml)

[Farewell to Whisky Mei](data/FarewelltoWhiskyMuseScore.mei)

XML Differences:
 
Size: The MusicXML uses a much greater quantitiy of lines of code than that of the MEI file (1,371 vs 310) this is mainly down to the way that the MEI file stores most details as attribites as one element whereas the Music XML nests them as child elements
 
Layout: One thing that MEI sacrifices compared to the MusicXML file is all of the code relating to MuseScore's own page setup as seen in the 'defaults' section, containing various dimensions and font information

The location of key, time, signature and clef: MusicXML puts this information inside the attributes tag, whereas MEI puts them inside scoreDef and staffDef

<iframe src="verovio.html" width="100%" height="900" style="border:1px solid #ccc;"></iframe>
