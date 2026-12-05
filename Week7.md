# Week 7: Further MEI encoding work 

[Week 1](README.md) · [Week 2](Week2.md) · [Week 3](Week3.md) · [Week 4](Week4.md) · [Week 5](Week5.md) · [Week 7](Week7.md) · [Week 8](Week8.md) · [Week 9](Week9.md) · [Week 10](Week10.md)

[Farewell to Whisky v2 (Mei)](data/FarewelltoWhiskyMuseScorev2.mei)
### Genre and Licensing 
When adding the genre, i put it under "Scottish fiddle tune" using `<notesStmt>` and `<annot type="genre">` inside `<work>`. I did this by following the hint in the instructions for the lab and then checked MEI Guidelines which explained that a notes statement hold `<annot>` elements, thus meaning that genre was a good fit for that location. For the licence, I used CC BY 4.0 within `<availability>` and `<useRestrict>`. I also know that as Gow died in 1807, and UK copyright lasts 70 years after death, the original music is in the public domain. However because my encoding is a new body of work, I can choose how others reuse it, and hence I chose CC BY because it lets anyone reuse my encoding as long as they credit me. I decided against a noncommercial licence as it would be strange to restrict a tune that has already existed in the public domain for so long. 

### Formatting the metadata
See my metaRAW page below, including the metadata of my score above the score, and additional comments on how the formatting could be improved, located below the score

<iframe src="metaRAW.html" width="100%" height="1000" style="border:1px solid #ccc;"></iframe>

### Reflection:

Genre was the hardest metadata field to justify. In Week 5, I discussed VIAF and linking Gow to it so his name couldn't be confused. However, by adding the genre metadata as "Scottish Fiddle Tune", i realised that it is my own wording, therefore another cataloguer might describe the same piece in a different manner which could lead to the piece potentially being missed by searches. So ultimately, replicating how I linked composer to VIAF, a similar thing could be done for Genre to make the catalogue more reliable, although this could limit how accurately each piece could be described.

### Sources:

- Creative Commons: https://creativecommons.org/build/
- MEI Guidelines: https://music-encoding.org/guidelines/v5/content/index.html
