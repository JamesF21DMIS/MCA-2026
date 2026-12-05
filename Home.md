
# Home Page

[Week 1](Home.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)

## Week 1

### Theme: Niel Gow and the Gow family’s printed fiddle music
  https://www.hms.scot/prints/copy/8/

### My own reflection regarding challenges to working with music and music-related data:

  ### Challenges of working with music data
Most of my own engagement with music comes through DJing and producing house music, which makes the problem of "music data" very visible. A modern dance track can't truly be accurately represented by a score. The raw data exists as an audio file exported from popular music production software like FL Studio or Ableton. Key information like credits, tempo and key is spread across streaming platforms or DJ software. Additionally details across these platforms are often incomplete or inconsistent. Yet, the Main challenges I have observed with working with music data are the following; 
- The first is access in the sense that a lot of music is restricted by copyright, paywalls or rare physical formats
- The second is curation and the way that decisions are made around what gets collected and how it is described.
- The third is representation, which is what I was trying to capture in my example of dance music, there is no single format whether that be score, recording or metadata, which captures a piece of music completely.

### How my theme displays these challenges
My theme is Niel Gow's printed fiddle music, centred on the online copy of the *First Book of Niel Gow's Reels* found on HMS.Scot. 

- **Authorship:** Although the book is published under Gow's name, it includes tunes by his family and friends, as well as pieces described only as "a very old tune". 
- **Notation versus practice:** Ultimately, as with all sheet music, the printed score is partly a commercial product for a domestic market of musicians and therefore not a straightforward record of how Gow played.

### Current curation and presentation
The main source for my theme is Historical Music of Scotland (HMS, HMS.Scot), a project that catalogues printed sources of Scottish fiddle music from the 1800s. The *First Book of Niel Gow's Reels* is presented as digitised page scans of a physical copy alongside a full tune list. HMS even describes the physical copy itself under the 'Copy Notes', noting that it is yellowed and signed by a previous owner, "Capt Simpson". Recordings of Gow's tunes, by contrast, are found separately on sites like Youtube and the Traditional Tune Archive platforms.

### Strengths and weaknesses
The scores that HMS uses are mainly photographs of pages, rather than machine-readable data, it is designed for specialists, and it doesn't link to recordings. In direct comparison, streaming platforms make the music easy to hear, but their metadata is commercial and says little about the historical source. Overall, the data for my theme is split across systems that don't connect to each other which poses a fair challenge. 

## Week 2: Niel Gow's Farewell to Whisky Transcription

### What the OMR engine got wrong
- **Mishandled the file:** Audiveris refused the PDF of the page I downloaded from HMS.Scot outright. The PDF was too big for Audiveris to handle it seemed so I had to crop the page to a just "Farewell to Whisky" as opposed to the full page which included another tune above it.
- **Structure:** it split one piece into two separate files when i went to export.
- **Text:** the title and caption were mangled. "Compofed for this 2d Edition" became "Ccmpoffd for thiS' Edition" and "Whisky" disappeared completely.
- **Key signature:** Audiveris only picked up one of the two flats in the key signature.

## Week 3: Verovio conversion and comparison between .MusicXML vs .Mei

- **Please see the following link:**(https://jamesf21dmis.github.io/MCA-2026/verovio.html)

## Week 4: music21 analysis

Firstly, I exported my transcription of Farewell to Whisky from MuseScore as a MIDI file, and then ran it through jSymbolic with the following boxes ticked: Range, Mean Pitch, Most Common Pitch Class, Last Pitch, and Most Common Rhythmic Value

[jSymbolic feature values (CSV)](data/jsymbolic-features.csv.csv)

Secondly I followed the music21 instructions and managed to extract a piano roll, pitch histogram, and a scatter plot of pitches:

![Piano roll of Farewell to Whisky](data/piano-roll.png)
![Pitch histogram of Farewell to Whisky](data/pitch-histogram.png)
![Scatter plot (pitches) of Farewell to Whisky](data/Scatterplot.png)

## Week 5: Metadata and MEI Encoding 

### Chosen Metadata

- Title i.e. "Farewell to Whisky"
- Artist i.e. "Niel Gow"
- Publisher i.e. "Gow & Son's"
- Date i.e. "1801"
- Key i.e. "B♭ Major"

### Updated MEI File
[Farewell to Whisky (MEI)](data/FarewelltoWhiskyMuseScore.mei)

### Reflection: 

The way I chose my five elements was by trying to hone in on considering who would use a catalogue of Gow's fiddle music. For example, Title and artist are basics that anyone would search by, however publisher and date matter more to historians that would be interested in how Scottish fiddle music was printed and distributed around 1800. Key is also useful to musicians that would look to replicate the piece. 

I also linked Niel Gow as an artist to his VIAF record using '@auth' and '@auth.uri'. I got this idea from the lecture slides as VIAF was listed as a common authority for people, so i followed the format of the lecture's example. I also think using an authority here is important as the name is often spelled as "Neil", in addition to there being multiple people named Niel Gow. I then added his life dates; 'startdate="1727" enddate="1807"' and checked them against the VIAF record so i was certain that it linked to the right person

Additionally, when looking at the lecture example, i noticed the composer was placed inside '<respStmt>', so i decided to just replicate this approach despite the MEI sample file I looked at using a '<composer>' element instead as I wanted to just align myself with the course's approach. Additionally, I put the key in '<worklist>', which describes the piece as a musical work. I then consulted HMS to find the publisher, "Gow & Son's"

### Sources Consulted

- Duguid, T., Lecture 6: "Description Best Practice", Music Curation and Analytics 26/27, University of Glasgow
- MEI Sample Encodings, *Aguado_Walzer_G-major.mei* (MEI 5.0): https://github.com/music-encoding/sample-encodings/tree/main/MEI_5.0/Music/Complete_examples
- Historical Music of Scotland, *First Book of Niel Gow's Reels*, 2nd edition (1801), Glasgow University Library Ca11-y.30: https://www.hms.scot/prints/copy/8/
-  VIAF, Gow, Niel, 1727–1807: https://viaf.org/viaf/183286907
-  Music Encoding Initiative, *MEI Guidelines v5*: https://music-encoding.org/guidelines/v5/content/index.html

## Week 7: Further MEI encoding work 

[Farewell to Whisky v2 (Mei)](data/FarewelltoWhiskyMuseScorev2.mei)
### Genre and Licensing 
When adding the genre, i put it under "Scottish fiddle tune" using '<notesStmt>' and '<annot type="genre">' inside '<work>'. I did this by following the hint in the instructions for the lab and then checked MEI Guidelines which explained that a notes statement hold '<annot>' elements, thus meaning that genre was a good fit for that location. For the licence, I used CC BY 4.0 within '<availability>' and '<useRestrict>'. I also know that as Gow died in 1807, and UK copyright lasts 70 years after death, the original music is in the public domain. However because my encoding is a new body of work, I can choose how others reuse it, and hence I chose CC BY because it lets anyone reuse my encoding as long as they credit me. I decided against a noncommercial licence as it would be strange to restrict a tune that has already existed in the public domain for so long. 

### Formatting the metadata
See my metaRAW page below, including the metadata of my score above the score, and additional comments on how the formatting could be improved, located below the score

[Farewell to Whisky, Metadata and Score](https://jamesf21dmis.github.io/MCA-2026/metaRAW.html)

## Week 8: Music As Sound

### 3-Track Table 

|                    | Track 1                                                                                                          | Track 2                                                                                    | Track 3                                                     |
|--------------------|------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| Title              | Niel Gow's Lament for the Death of his 2nd Wife                                                                  | 71st Highlander's Farewell to Edinburgh / Pipe-Major Gray's Farewell to the Glasgow Police | Stirling Castle / Harvest Home                              |
| Artist             | Jerald Franklin Archer                                                                                           | John MacFadyen                                                                             | William Craig                                               |
| Copyright          | Attribution 3.0 United States                                                                                    | Attribution-NonCommercial-NoDerivs 4.0 International                                       | Attribution-Noncommercial-Share Alike 2.5 UK: Scotland      |
| Genre              | Scottlish Fiddle Music                                                                                           | Scottish Traditional Music, Highland bagpipes                                              | Scottish Fiddle Music                                       |
| Source             | Internet Archive: https://archive.org/details/NielGowsLamentForTheDeathOfHis2ndWifePerformedByJeraldFranklin_463 | Internet Archive: https://archive.org/details/raretunes-mac-fadyen-71st-highlanders        | Internet Archive: https://archive.org/details/craighornpipe |
| File/Audio Format  | MP3                                                                                                              | FLAC                                                                               | MP3                                                         |
| Number of Channels | 1                                                                                                                | 2                                                                                          | 2                                                           |
| Sample Rate        | 22,050Hz                                                                                                         | 44,100Hz                                                                                   | 22,050Hz                                                    |
| Bits per second    | 64kbps                                                                                                           | 468kbps                                                                                    | 64kbps                                                      |
| Duration           | 2:09                                                                                                             | 3:27                                                                                       | 2:00                                                        |


### Task 2 Images

Niel Gow's Lament For The Death Of His 2nd Wife 2nd Version

![Niel Gow's Lament Waveform](data/NielGowsLamentForTheDeathOfHis2ndWife2ndVersion%20Waveform.png)
![Niel Gow's Lament Spectrogram](data/NielGowsLamentForTheDeathOfHis2ndWife2ndVersion%20Spectrogram.png)

71st Highlander's Farewell to Edinburgh / Pipe-Major Gray's Farewell to the Glasgow Police

![71st Highlander's Farewell to Edinburgh Waveform](data/RaretunesMacFadyen71stHighlanders%20Waveform.png)
![71st Highlander's Farewell to Edinburgh Spectrogram](data/RaretunesMacFadyen71stHighlanders%20Spectrogram.png)

Stirling Castle / Harvest Home

![Stirling Castle / Harvest Home Waveform](data/Stirling%20Castle,%20Harvest%20Home%20Waveform.png)
![Stirling Castle / Harvest Home Spectrogram](data/Stirling%20Castle,%20Harvest%20Home%20Spectrogram.png)


## Week 9: Analysing and extracting data from audio

## Task 1: Extract features

I reused the three Week 8 recordings. Each track was then analysed in Sonic Visualiserusing the Queen Mary plugins, each track had an MFCC, Spectrogram and Chromagram pane, with each pane being exported as an CSV. The spectrogram CSV files were actually too big for GitHub, but they remain present through my screenshots and instead are stored local to my laptop.

Niel Gow's Lament (Jerald Franklin Archer)

![Niel Gow's Lament: MFCC, spectrogram and chromagram](data/Screenshot%202026-12-04%20125658.png)

71st Highlander's Farewell to Edinburgh (John MacFadyen)

![MacFadyen: MFCC, spectrogram and chromagram](data/Screenshot%202026-12-04%20131921.png)

Stirling Castle / Harvest Home (William Craig)

![Stirling Castle: MFCC, spectrogram and chromagram](data/Screenshot%202026-12-04%20132238.png)

Raw data (CSV): [Gow MFCC](data/Niel%20Gow%20MFCC%20Data.csv) · [Gow Chroma](data/Niel%20Gow%20Chromagram%20Data.csv) · [MacFadyen MFCC](data/MacFadyen%20MFCC%20Data.csv) · [MacFadyen Chroma](data/MacFadyen%20Chromagram%20Data.csv) · [Stirling Castle MFCC](data/Craighornpipe%20MFCC%20Data.csv) · [Stirling Castle Chroma](data/Craighornpipe%20Chromagram%20Data.csv)

### Task 2: Compute and visualize features with histograms

**Niel Gow's Lament**

![Niel Gow MFCC histograms](data/Niel%20Gow%20Histograms.png)

**71st Highlander's Farewell to Edinburgh**

![MacFadyen MFCC histograms](data/MacFadyen%20Histograms.png)

**Stirling Castle / Harvest Home**

![Stirling Castle MFCC histograms](data/Craighornpipe%20Histograms.png)

### MFCC Histogram discussion:

Looking at the histograms, its clear there are significant differences between my 3 selected tracks. In the first of the 20 histograms produced, Gow's Lament sits around -14,  Stirling Castle (craighornpipe) around -10 and MacFadyen at around -8.5. The second of the 20 histograms is then able to separate them more clearly, MacFadyen being around 0, Gow around 1.6 and Stirling Castle around 5. 

Because MFCC's describe timbre, I had then expected the bagpipes to stand out most, which they did. The constant tone shows as a very narrow spike in feature 0, whereas the two other fiddle tracks are much more spread. However I didn't expect the fiddle recordings to differ so much in feature 1, but I think this could be explained by the fact that Stirling Castle is an older recording of lower quality. One limitation is that MacFadyen had much more frames, 8,936 vs 2781 for Gow and 2596 for Stirling Castle / Harvest Home. This means that MacFadyen's bars look bigger purely ebcause there's more frames.

## Week 10: Audio similarity & transcription

### Task 1: Similarity

I used the Week 10 similarity notebook and replaced the three country tracks with my three week 9 chromagraph CSVs. My tracks were renamed to fit the notebook's file naming and thus ensure the code ran as usual.

![Chroma similarity matrix](data/similarity_matrix.png)

[Similarity notebook](data/week10similarity_20191125a.ipynb)


### Task 2: Transcription

Original Score:

![Original score of Farewell to Whisky](data/FarewelltoWhiskyMuseScore.png)

Automatic Transcription from Sonic Visualiser:

![Automatic transcription of Farewell to Whisky](data/FarewellToWhiskyTranscribed.png)

Comparing my original transcription of Farewell to Whisky with that of the automatic transcription from Sonic Visualiser was quite a shock and the result was vastly inaccurate. One of the most obvious changes that had occurred was the key. My original is in B-flat major, but the transcription had then been changed, being given three sharps instead. Additionally lots of chords had been input where instead there should only be one note at a time. Furthermore, its clear that Sonic Visualiser had gotten very confused due to detecting notes stacked on top of eachother. Another thing i noticed was that the title, composer, and instrument have all disappeared. 
