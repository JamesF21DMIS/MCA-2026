# Week 9: Analysing and extracting data from audio

[Week 1](README.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)

## Task 1: Extract features

I reused the three Week 8 recordings. Each track was then analysed in Sonic Visualiser using the Queen Mary plugins, each track had an MFCC, Spectrogram and Chromagram pane, with each pane being exported as an CSV. The spectrogram CSV files were actually too big for GitHub, but they remain present through my screenshots and instead are stored local to my laptop.

Niel Gow's Lament (Jerald Franklin Archer)

![Niel Gow's Lament: MFCC, spectrogram and chromagram](data/Screenshot%202026-12-04%20125658.png)

71st Highlander's Farewell to Edinburgh (John MacFadyen)

![MacFadyen: MFCC, spectrogram and chromagram](data/Screenshot%202026-12-04%20131921.png)

Stirling Castle / Harvest Home (William Craig)

![Stirling Castle: MFCC, spectrogram and chromagram](data/Screenshot%202026-12-04%20132238.png)

Raw data (CSV): [Gow MFCC](data/Niel%20Gow%20MFCC%20Data.csv) · [Gow Chroma](data/Niel%20Gow%20Chromagram%20Data.csv) · [MacFadyen MFCC](data/MacFadyen%20MFCC%20Data.csv) · [MacFadyen Chroma](data/MacFadyen%20Chromagram%20Data.csv) · [Stirling Castle MFCC](data/Craighornpipe%20MFCC%20Data.csv) · [Stirling Castle Chroma](data/Craighornpipe%20Chromagram%20Data.csv)

## Task 2: Compute and visualize features with histograms

### Spectrogram Histograms:

**Niel Gow's Lament**

![Niel Gow spectrogram histograms](data/Niel%20Gow%20Spectrogram%20Histogram.png)

**71st Highlander's Farewell to Edinburgh**

![MacFadyen spectrogram histograms](data/MacFadyen%20Spectrogram%20Histograms.png)

**Stirling Castle / Harvest Home**

![Stirling Castle spectrogram histograms](data/Craighornpipe%20Spectrogram%20Histograms.png)

### Chromagram Histograms:

**Niel Gow's Lament**

![Niel Gow chroma histograms](data/Niel%20Gow%20Chroma%20Histograms.png)

**71st Highlander's Farewell to Edinburgh**

![MacFadyen chroma histograms](data/MacFadyen%20Chroma%20Histograms.png)

**Stirling Castle / Harvest Home**

![Stirling Castle chroma histograms](data/Craighornpipe%20Chroma%20Histograms.png)

### MFCC Histograms:

**Niel Gow's Lament**

![Niel Gow MFCC histograms](data/Niel%20Gow%20Histograms.png)

**71st Highlander's Farewell to Edinburgh**

![MacFadyen MFCC histograms](data/MacFadyen%20Histograms.png)

**Stirling Castle / Harvest Home**

![Stirling Castle MFCC histograms](data/Craighornpipe%20Histograms.png)

### MFCC Histogram discussion:

Looking at the histograms, its clear there are significant differences between my 3 selected tracks. In the first of the 20 histograms produced, Gow's Lament sits around -14,  Stirling Castle (craighornpipe) around -10 and MacFadyen at around -8.5. The second of the 20 histograms is then able to separate them more clearly, MacFadyen being around 0, Gow around 1.6 and Stirling Castle around 5. Because MFCC's describe timbre, I had then expected the bagpipes to stand out most, which they did. The constant tone shows as a very narrow spike in feature 0, whereas the two other fiddle tracks are much more spread. However I didn't expect the fiddle recordings to differ so much in feature 1, but I think this could be explained by the fact that Stirling Castle is an older recording of lower quality. One limitation is that MacFadyen had many more frames, 8,936 vs 2,781 for Gow and 2,596 for Stirling Castle / Harvest Home. This means that MacFadyen's bars look bigger purely because there's more frames.

### Reflection:

The Moodle template was built for the 20 MFCC features, so I adapted it to plot 12 panels for the chromagrams, one for each chroma bin. Upon reflection, this shows how much the code shapes what a histogram shows. i.e. the template plotted only the first 20 spectrogram bins, despite there being over 500 bins for the spectrograms, (512 for the 71st Highlander's Farewell to Edinburgh, and 513 for both Niel Gow's Lament and Stirling Castle / Harvest Home), this meant that my histograms only show a fraction of that frequency range which limits how fairly these tracks can be compared.  
