#Languages & Translations - DRAFT  

##Transifex - managing the translation process

The files within LearnOSM have a suffix of .md  and are in the **markdown** format. The Transifex site does not entirely understand this format, but it will accept the files with their original filename, if they are described as a .txt file when uploading them. 

To submit a file/module for translaton, navigate to <https://www.transifex.com/hotosm/learnosm-1/content/> and click on the green button **+ Add New Resource** which will launch a window 



##Adding New Languages
This involves editing 3 files;

/all-translation.json  
/_config.yml  
/_layouts/default.html  

###all-translation.json
Controls the language fields at the top of each web page. Adding a new language involves adding a section with this format (just copy & paste an existing section and then alter the two letter iso code explained below).    

	]
      },{
	"lang":"nb",
		"chapters":[
	  {% for post in site.posts %}
	  {% if {{post.lang}} == 'nb' %}
	  {% unless post.nosearch %}
	      {% include post.json %},
	  {% endunless %}
	  {% endif %}
	  {% endfor %}
	  {"label":"",
	   "url":""}
	]

In this instance **nb** is the two digit [iso 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).   
>Please note that **no** CANNOT be used as github reads this as a negative statement & does not display the page.

###config.yml  
Use copy and paste to add a section, for instance  

    nb:  
    tagline: "Lær deg OpenStreetMap steg for steg"  
    contribute: "Hjelpe oss å forbedre våre guider"  
    trainingspan: "Kan du hjelpe til med å organisere workshops?"  
    training: "Se her for øvelser for denne guiden (på norsk)"  
    feedbackspan: "Var dette kapittelet nyttig?"  
    feedback: "Gi oss tilbakemelding og hjelp oss med å forbedre guidene!"  
    getstarted: "Kom i gang"  


###_layouts/default.html  
Use an html editor such as [Bluefish editor](http://bluefish.openoffice.nl/index.html), scroll through the file until you find this section  

     <div class="fillG cell12" id="banner-top">
      <small class='language-switcher marginL cell6 cf'>
        <a lang='en'>English</a> |
        <a lang='de'>Deutsch</a> |
        <a lang='es'>Español</a> |
        <a lang='fr'>Français</a> |
        <a lang='hr'>Hrvatski</a> |
        <a lang='bi'>Bahasa Indonesia</a> |
        <a lang='it'>Italiano</a> |
        <a lang='ja'>日本語</a> |
        <a lang='nb'>Norsk</a> |
        <a lang='nl'>Netherlands</a> |
        <a lang='pt'>Português</a> |
        <a lang='ru'>Русский</a> |
        <a lang='sw'>Kiswahili</a> |
        <a lang='uk'>Українська</a> |
        <a lang='zh'>Simplified Chinese</a>
      </small>

& add an appropriate line before saving.  