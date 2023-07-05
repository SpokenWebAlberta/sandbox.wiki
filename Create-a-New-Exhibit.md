## 1. Create a Copy of Exhibit-Template
## 2. Check Layout is “exhibit”
## 3. Update rest of metadata accordingly

## 4. Add Audio Files
- To generate the objects pages, the SpokenWeb collections metadata is scraped from Aviary and stored as a .csv file (“data.csv”) located in the “_data” folder.
- Every audio file has a unique identifier, which is listed in the “Aviary ID” column of the “data.csv” file. For example, the file “Michael Ondaatje, Stephen Scobie, Doug Barbour, and Bert Almon at University of Alberta, 1971” has an Aviary ID of 59207.
- Under “featured objects” in the exhibit metadata, add the Aviary ID numbers of the audio files that you would like to include in the exhibit collection.
- Use one ID per line, with a single dash (see example).
<img width="476" alt="Exhibit-1" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/0870d086-622f-4f6d-91a0-602cd21b2611">


## 5. Add Images

- Images are added in Markdown using HTML.
- After you’ve uploaded the image to the “img” folder, add the file path to “img src” in the curly brackets.

<img width="697" alt="Exhibit-2" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/d6677043-5813-4422-8cbe-31191c5d657d">

- The “div class” determines how the image is formatted in css
- Use “figure” to center the image and “figure left” or “figure right” to place the image accordingly.

<img width="706" alt="Exhibit-3" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/29b3996b-9f15-45df-95e2-6eff5ff25c06">

- The “figcaption” describes the image.
- Label captions as “Fig. 1” or “Fig. 2,” according to the order that they appear in the exhibit.

<img width="703" alt="Exhibit-4" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/9a112ed0-d298-447b-87cb-9afb0d67d1d0">

## 6. Cite Images
- Add the full image citation under Footnotes (see below).
- Image citations are added underneath Notes heading, but before the footnotes begin.
- Do not format figure citations like footnotes (i.e. with square brackets), simply type out in full.
- Titles are italicized.

## 7. Add Footnotes
- In Markdown, footnotes are added to the bottom of the page, under ### Notes.

<img width="580" alt="Exhibit-5" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/eb8c53ee-e642-4926-a65f-14172303d192">

- Add footnotes to the text using square brackets and a hat symbol, followed by the footnote number (e.g. [^1]).

<img width="486" alt="Exhibit-6" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/f21b9c10-1a52-429b-8ea5-882a189486fa">

- Then, add the footnote at the bottom, using the square bracket, hat symbol, and number followed by a colon.

<img width="367" alt="Exhibit-7" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/7ff4e71d-e3c8-4b89-a1f6-d66b9d01db1e">

*NOTE: Footnotes should be written in standard MLA format.
