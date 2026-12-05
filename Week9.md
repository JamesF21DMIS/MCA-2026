## Week 9: Analysing and extracting data from audio

[Week 1](README.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)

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
