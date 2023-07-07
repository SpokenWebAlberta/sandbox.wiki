## 1. Create a Copy of Exhibit-Template
- Navigate to the 'exhibits' subdirectory.
- Open the 'exhibit-template.md' file.
- On the top right panel, click 'copy' to copy the raw file.

## 2. Create a New File
- On the top-right panel, click 'Add file' > 'Create new file'.
- Give the file a new title. *Note: As with all Markdown pages, the file must end in .md (eg. Celebrations.md)

## 3. Paste Code
- In the upper-right corner, click the pencil icon to edit file.
- Paste template code.

<img width="252" alt="Event-9" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/884902fb-e337-46cc-9292-6421598c0c8d">


## 4. Update Metadata

**Check Layout is “exhibit”**

<img width="303" alt="Exhibit-9" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/d94cd926-04cd-4ab8-b092-d935863d4e73">

**Update Metadata Fields**
- subtitle
- author
- publish_data
- permalink
- featured_image
- description

## 5. Add Audio Files
**Locate Aviary ID**
- To generate the objects pages, the SpokenWeb collections metadata is scraped from Aviary.
- The spreadsheet is stored as a .csv file (“data.csv”) located in the “_data” subdirectory.
<img width="283" alt="Exhibit-11" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/8d79a1b6-b2d6-4691-90b6-bb9a6285def4">


- Every audio file has a unique identifier, which is listed in the “Aviary ID” column of the “data.csv” file. For example, the file “Michael Ondaatje, Stephen Scobie, Doug Barbour, and Bert Almon at University of Alberta, 1971” has an Aviary ID of 59207.
<img width="435" alt="Exhibit-10" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/363fb432-4139-4014-8f76-8d289ee5078c">



**Add Object IDs to Metadata**
- Under 'featured_objects' in the exhibit metadata, add the Aviary ID numbers of the audio files that you would like to include in the exhibit collection.
- Use one ID per line, with a single dash (see example).
<img width="476" alt="Exhibit-1" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/0870d086-622f-4f6d-91a0-602cd21b2611">


## 6. Add Images

<img width="548" alt="Exhibit-8" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/f31da2ff-7c61-4a71-9ea3-f88ee196a36c">

**Upload Images**
- Upload images to the 'img' subdirectory *Note: make sure image titles have NO spaces

**Set Featured Image**
- In the Markdown header, add the filename to the 'featured_image' metadata field

**Add Images to Exhibit Page**
- Images are added to Markdown pages using HTML.
- Use the following syntax:

<img width="697" alt="Exhibit-2" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/d6677043-5813-4422-8cbe-31191c5d657d">

**Image Formatting**
- The div class determines how the image is formatted in css.
- Use 'figure' to center the image and 'figure left' or 'figure right' to place the image accordingly.

<img width="706" alt="Exhibit-3" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/29b3996b-9f15-45df-95e2-6eff5ff25c06">

**Image Captions**
- The 'figcaption' describes the image.
- Number captions 'Fig. 1', 'Fig. 2', etc. according to the order that they appear in the exhibit.

<img width="703" alt="Exhibit-4" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/9a112ed0-d298-447b-87cb-9afb0d67d1d0">

**Image Citations**
- Add the full image reference (in MLA style) to the bottom of the pages, directly below the Notes heading but before the footnotes begin (see example below).
- Do not use footnote syntax (i.e. hat symbol and colon), simply type out in full.

## 7. Add Footnotes
**Footnote Placement**
- In Markdown, footnotes can be added to pages using the following syntax.
- At the bottom of the page, insert three dashes.
- Then add the heading ## Notes.

<img width="580" alt="Exhibit-5" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/eb8c53ee-e642-4926-a65f-14172303d192">

**In-Text Footnote**
- In-text citations are inserted using square brackets and a hat symbol, followed by the footnote number (e.g. [^1]).
- Clicking on the footnote will open a link to the reference at the bottom of the page.

<img width="486" alt="Exhibit-6" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/f21b9c10-1a52-429b-8ea5-882a189486fa">

**Citation**
- Under ### Notes, add the corresponding footnote number in brackets, plus a colon.
- After the colon, insert the citation.

<img width="367" alt="Exhibit-7" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/7ff4e71d-e3c8-4b89-a1f6-d66b9d01db1e">

*NOTE: The full citation should be written in MLA format.

## 8. Add Exhibit to Main Menu
- In the main directory, navigate to the '_config.yml' YAML file.
- Under 'SITE MENU SETTINGS' scroll to 'menu' > 'label: 'Featured Exhibits'
- Under 'sub' add a new 'label' and 'link' for the exhibit.

