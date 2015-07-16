Why we need them
----------------

There are something in the region of 100 guides in [Learnosm](http://learnosm.org/en/) many of which appear in several languages. However most guides lack at least one language, and which leads to '404' or 'broken link' messages.  

For instance, go to [Putting Maps on a Website with Mapbox](http://learnosm.org/en/map-design/mapbox/), then click on the link for [French](http://learnosm.org/fr/map-design/mapbox/) and you will see a web page indicating **404:Page Not Found**, which is not particularly helpful as you now do not know which languages that particular guide may be available in. Furthermore, if you start in French on the site, and search for **Putting Maps on a Website with Mapbox** you will receive no hits. 

Interim Guides are being created to improve this situation. For instance, in any language, search for **wiki** and you will get a hit for **Editing the OSM Wiki**, which when clicked on will display a [Page similar to this Russian version](http://nick-tallguy.github.io/ru/intermediate/editing-the-wiki/). You can now see which languages the guide is available in, and chose something that may help you. Furthermore there is a short link to the [Transifex site ](https://www.transifex.com) where our translations are taking place. So, instead of a broken link, we now have information helping to solve our problem, and we have information on how we can help to translate the site. 

The Aim
-------
is to produce a guide for each missing language guide. You can view the [current position in relation to guides within LearnOSM in this 'read only' document](https://docs.google.com/spreadsheets/d/1NlJHTYAYpyyF5o9D8UMAsSzFG7lHY2cIi2mzncx530w/edit?usp=sharing). Click on the tab relating to a [staging site](http://nick-tallguy.github.io/en/), which is where we test things before passing them on to LearnOSM. The third column onwards on this spreadsheet relates to a language identified by its two letter ISO code (there are variations - the site cannot cope with 'no' so 'nb' has been used). Make sure you scroll down - there are currently 111 rows in use on this spreadsheet.  

As you scroll down, you will start to see the word 'missing' appearing in cells, which indicates that there is no guide available in that language, and no interim guide has been created either. You should also see at least a few cells that have been coloured khaki, and have the word **Interim** in the cell.

Producing an Interim Guide using the GitHub website tools
---------------------------------------------------------
1.  Look at the [site audit spreadsheet](https://docs.google.com/spreadsheets/d/1NlJHTYAYpyyF5o9D8UMAsSzFG7lHY2cIi2mzncx530w/edit?usp=sharing) and establish which guide you would like to produce an interim guide for. 
2.  See which languages that guide is actually available in, and navigate within [the staging site on Github](https://github.com/Nick-Tallguy/Nick-Tallguy.github.io)  
3.  Using your mouse click on **_posts** then the two letter code for the language where a guide already exists, for instance **en** - I'm going to chose **/coordination/** and the file **0500-10-25-tasking-manager.md**. Your initial view of the file will be formatted, and to see it in its 'raw' state you need to click on the pencil symbol, & when the guide displays it's header will look something like this  
**---  
layout: doc  
title: Tasking Manager  
permalink: /en/coordination/tasking-manager/  
lang: en  
category: coordination  
---  

# Tasking Manager**   
etc..