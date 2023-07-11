## 1. Create copy of Event-Template
- Navigate to the 'events' subdirectory.
- Open the 'event-template.md' file.
- On the top right panel, click 'copy' to copy the raw file.

<img width="250" alt="event-10" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/cc74e372-37e5-4395-890f-035309ebbb81">


## 2. Create a New File
- Navigate back to the 'events' subdirectory.
- On the top-right panel, click 'Add file' > 'Create new file'.
<img width="250" alt="event-11" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/376f69e7-bfc1-44c7-8c28-36c5ec7bdb56">


- Give the file a new title.
 *Note: Must end in .md (eg. Symposium.md)

<img width="500" alt="Event-4" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/f957d690-0751-4b0f-a494-b7aa0d341419">


## 3. Paste Code
- In the upper-right corner, click the pencil icon to edit file.

<img width="252" alt="Event-6" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/b11efc21-cc35-4a22-b5b8-5dc53243cbd3">

- Paste template code into the main body.


## 4. Update Metadata
**Check Layout is “event”**

<img width="498" alt="Event-8" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/06f01f61-7fd7-4e1b-93d5-64ad40a2ccf0">


**Fill out the Following Metadata Categories**
- title
- event_date
- event_end
- event_location
- permalink
- featured_image

## 5. Add Images
- In the main directory, navigate to the 'img' subfolder.
- Click 'add File' > 'Upload files.'
- Drag and drop image files into the folder.
*Note: make sure image titles have NO spaces.
- On the event page, add the image filename to the 'featured_image' metadata category.
- **e.g.**
```featured_image: /img/Symposium-Logo-Black-nobg.png```


## 6. Add Registration Button
- In Markdown, buttons are added using a class and CSS styling.
- Use the following syntax (below) to create a registration button.
- In the brackets, replace 'https://examplelink.com' with your own link.
- **e.g.**
```[Register](https://examplelink.com){: .btn2}```

## 7. Save Changes
### Commit 
- Once you are finished editing, at the top-right click 'Commit Changes.'
<img width="315" alt="event-13" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/ea2f4b40-5fa2-497c-af2d-1f9d6f7beca2">

### Commit Message
- All commits must have a short message, summarizing the changes.
- You can add additional notes below in the 'Extended description' box.
<img width="501" alt="event-14" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/e2286495-ef22-488a-9bec-eb68cd7ea86e">


### Commit Directly vs. Branching
- If you are satisfied with your changes and would like to publish your page on the website, select 'Commit directly to the main branch.'
- OR select 'Create a new branch' to save changes and continue editing (see Branching).
- Then click 'Commit.'
<img width="472" alt="event-16" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/465370dd-4576-48bf-b4f9-8cb183d5bbc4">

