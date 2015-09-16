**Notes:** 
- The timelines use a Javascript library called TimelineSetter from ProPublica. Full docs at http://propublica.github.io/timeline-setter/. I'd recommend doing a quick review of the docs before installing.
- When you run the tool, it looks for a CSV file to parse and outputs static assets, including an HTML file of the actual timeline, CSS and Javascript. The campaign pages on CounterPAC iframes the outputted HTML file.
- The CSV file is created from a spreadsheet template (link below).
- Install the library by running `gem install timeline_setter` in Terminal. The tool has only been tested on OSX, so it's advised not to use Windows computers to use the tool.

***

Spreadsheet for CSV (should copy and save under CounterPAC Google account):
https://docs.google.com/spreadsheets/d/1kKfJ1X6aOKZfTH6OtW-nRmps6QR_q8X9Y_3e9LZVKy4/edit#gid=1501882155

***

1. Choose the sheet for the campaign timeline you're adding to. Create a new row for the campaign item. 
2. 
  *    **Date:** is used to figure out where in the timeline the event should show up. Events with the same date will overlap each other, so **it's important stagger the dates out** so the events are individually visible. 

        For example, if 4 events happened on July 4, you can list them as July 1/2/3/4. This will NOT affect the display date. 

        ![](http://kong.dreamhosters.com/grabs/dy/mas7dls1kw0gw.png)
  *    You can leave `display_date`, `description`, and `link` blank. These are not used in the customized CounterPAC timeline, but is necessary to keep in the spreadsheet/CSV for the timeline tool. 
  *    **Series:** In the dropdown, select a type for the timeline item you're adding. 
    
    _(Print ad, Broadcast ad, Meeting, Campaign Communication, Pledge Proposal, Candidate Pledge Agreement)_
  *    **HTML (1/3):** In the first sheet in the timeline spreadsheet, choose a template _(vertical image, horizontal image, press, no image, no image with link)_ you'd like to use for your timeline item. Insert the missing content per template type you've chosen. 

       **HTML (2/3):** If you have chosen one with an image, save it to _/timelines/images/_ in the project. Image URL references in the HTML should be: http://www.counterpac.org/timelines/images/name_of_file.jpg

       **HTML (3/3):** Copy the template HTML and paste it into the spreadsheet in the "HTML" field.

3. Save the sheet as CSV (File > Download as > Comma-separated values - CSV). You can save directly into the project in the _/timelines_ folder.
4. In terminal, you want to run the CSV file through the Timeline Setter tool. The command is `timeline-setter`. The tricky part is not to overwrite the CSS and Javascript files. These are completely custom, so if they're overwritten, the timeline will look broken. This is how I avoid it.
    *     In Terminal, go to the CounterPAC project and into the _/timelines_ subdirectory. Your CSV should be in this folder.
    *     Run the command: `timeline-setter -c name-of-csv-file.csv -o temp`. This will convert the CSV file you just made into the timeline HTML, along with other asset files, into a new folder called _temp_ (inside _/timelines_).
    *     Move the HTML file out of the _/timelines/temp_ folder and into the _/timelines_ folder.
    *     Delete the _/timelines/temp_ folder (to clean things up).
    *     If you are updating an existing timeline, replace the old campaign timeline HTML file with the new one you created.
    *     If this is a new campaign timeline, rename the HTML file to whatever you want. You will need to reference the file name later.

***

**Timeline for mobile:**

- If updating an existing timeline:
    *     Copy and paste the new CSV content into the corresponding CSV in *_data/timelines*. 
- If this is a new timeline, save the new CSV under *_data/timelines*. You'll need to reference the file name later.