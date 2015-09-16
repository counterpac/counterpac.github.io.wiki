#### Create the page:
1. Create a new folder under */campaigns*. Name should be unique, will be used in the URL (ex. www.counterpac.org/campaigns/name-of-folder).
2. Make a new file under the folder you just created, named `index.html`.
3. Take an existing `index.html` from another campaign and copy and paste the contents of the file into the one you just created.

#### Add content to intro section:
1. Add images for candidates to folder */images/campaigns*. File should be 170x200px. Color photo is fine.
2. Replace the content below for the intro section of the page. Page is flexible to expand vertically with the copy (no character limit on copy).

   ![](http://kong.dreamhosters.com/grabs/7e/r057nvi9s0kcg.png)
```
<section class="race_details">
  <header>
    <h1 class="mbn">[RACE NAME + YEAR]</h1>
    <h2 class="h3 invert">
      Goal: <a href="{{ site.url }}/pledges/[PLEDGE URL PERMALINK]/">[PLEDGE NAME]</a>
    </h2>
  </header>
  <div class="overview clear">
    <div class="candidates">
      <img src="{{ site.url }}/images/campaigns/[CANDIDATE 1 PIC FILE]" class="candidate1">
      <img src="{{ site.url }}/images/campaigns/[CANDIDATE 2 PIC FILE]" class="candidate2">
    </div>
    <div class="text_summary translucent invert">
      <strong class="h2 emphasis under_emphasis">[CAMPAIGN SHORT SUMMARY]</strong>
      <p>[CAMPAIGN LONG SUMMARY]</p>
    </div>
  </div>
</section>
```

#### Add timeline (interactive, horizontal version):
1. You'll need to create a timeline through the TimelineSetter tool first. Please refer to
[https://github.com/theresachien/counterpac-test-launch/wiki/Update-campaign-timelines](https://github.com/theresachien/counterpac-test-launch/wiki/Update-campaign-timelines)
2. Replace the name of the HTML file in the iframe tag:

`<iframe src="{{ site.url }}/timelines/name-of-timeline-file.html" frameborder="0" scrolling="no" width="100%" height="700"></iframe>`

#### Add vertical timeline for mobile 
1. Bypass all the styles for the vertical timeline - you just need to make one change in the code block of:
```
<ul class="timeline-items">
  {% for race in site.data.timelines.[NAME OF CSV] %}
    <li>
      <span class="type-icon {{ race.series | downcase | replace:' ','_' }}">{{ race.series }}</span>
      {{ race.html }}
    </li>
  {% endfor %}  
</ul>
```

2. You should have also another timeline CSV saved under *_data/timelines*. Replace `[NAME OF CSV]` with just the name portion of the file (so not the `.csv`).

    Ex. `{% for race in site.data.timelines.2014_AL %}`