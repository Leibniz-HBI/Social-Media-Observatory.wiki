# Instagram Tool List


Welcome to the Instagram Tools.
This list aims to provide an overview of useful tools that can be used for research on Instagram. If you face problems or issues with one of the applications within the list, feel free to post an [Issue](https://github.com/Leibniz-HBI/Social-Media-Observatory/issues) on our repo. It helps us to maintain this list. 

## Overview

The following tools all have the ability to search for a certain username, hashtag, location or post and collect the connected data from your search query. All tools download the connected media, comments and related hashtags. The list below is prioritized by the tools we would recommend the most to the one we would recommend the least. 

Most of the following Instragram tools are so called scrapers, which work without an official API Key. Please be aware that with the use of these Tools, you might violate the [Terms of Use](https://help.instagram.com/581066165581870) from Instagram. Despite being public, Instagram data can be very personal. Ensure to inform yourself thoroughly and to follow data protection laws and other ethical guidelines that apply to your research *before* starting your data collection.

### Useful Scrapers
![Overview](https://abload.de/img/bildschirmfoto2020-02hljxy.png)

**Keys**

* _User Info_: In general, scraping number of posts, followers/followings and username. 
* _Media_: Feature includes the scraping of videos and pictures. 
* _Followers/Followings_: Allows you to download a list of all followers/followings from one or more accounts. 
* _Login Module_: The scraper can log you into an account. 
* _Posts_ and _Hashtags_: In general the function to scrape posts and seek posts for a certain hashtag. 
* _MetaData_: Includes all data other than the actual posts, user-info, media or followers. This includes location and user-ID, which is crucial to maintain a database.

## Description

### [1. Instamancer](https://adamsm.com/instamancer/)<br>

> Instamancer is a scraping tool used in Instagram data mining and analysis projects.

**Notable Features:**

* Stream files to a [depot](https://github.com/ScriptSmith/depot)  
* creates timestamps, collects Tagged users

**Installation via:** npm, npx and git

[Documentation and Usage](https://adamsm.com/instamancer/)<br>
[Github and Download](https://github.com/ScriptSmith/instamancer)


### [2. Instaloader](https://instaloader.github.io/)<br>

> Instaloader is a tool to download pictures (or videos) along with their captions and other metadata from Instagram.

**Notable Features:**

* automatically detects profile name changes and renames the target directory accordingly
* allows fine-grained customization of filters and where to store downloaded media

**Installation via:** pip3

[Documentation and Usage](https://instaloader.github.io/)<br>
[Github and Download](https://github.com/instaloader/instaloader)
<br>

### [3. Instagram Scraper](https://github.com/rarcega/instagram-scraper)<br>

> instagram-scraper is a command-line application written in Python that scrapes and downloads 
instagram photos and videos. Use responsibly.

**Notable Features:**

* Simple Media Scraper. Youou can scrape media by searching a hashtag, location or username. It will download the metadata alongside. 

**Installation via:** pip 

[Documentation and Usage](https://github.com/rarcega/instagram-scraper)<br>
[Github and Download](https://github.com/rarcega/instagram-scraper)

### [4. Instaphyte](https://github.com/ScriptSmith/instaphyte)

> Fast and simple Instagram hashtag scraper. Instaphyte was developed as a fast and simple alternative to the Instamancer (same developer). Instaphyte can be used for exploratory analysis of hashtags and locations. For a more powerful scraper [Instamancer](https://adamsm.com/instamancer/) is recommended.

**Known Issues and Limitations**
* You can only search by hashtag and location.

**Installation via:** pip or git

[Documentation and Usage, Github and Download](https://github.com/ScriptSmith/instaphyte)
<br>

### [5. Instalooter](https://github.com/althonos/InstaLooter)

> InstaLooter is a program that can download any picture or video associated from an Instagram profile, without any API access. It can be seen as a re-implementation of the now deprecated InstaRaider developed by @akurtovic.

[Documentation and Usage](https://instalooter.readthedocs.io/en/latest/usage.html)<br>
[Github and Download](https://github.com/althonos/InstaLooter)

**Installation via:** pip

### [6. Instagram Private API](https://github.com/ping/instagram_private_api)

> A Python wrapper for the Instagram private API with no 3rd party dependencies. Supports both the app and web APIs. Hasthags, locations, users and posts can be downloaded. Access to private feeds possible, but no batch mode.
**Please note, that this application needs a API-Key from Instagram. This is not easy to accomplish. If you have one, this tool is very powerful.**

**Known Issues and Limitations:**
* The Instagram Private API only functions with a [Business API from Instagram](https://www.instagram.com/developer/). This is very hard to get, as a simple researcher. Therefore this application is at the end of our list. 

**Notable Features:**
* If you have a API Key from Instagram, your restrictions are very limited towards what you can scrape and how fast. You can check the requirement and how to request one right here on the [developers page from Instagram](https://www.instagram.com/developer/)

**Installation via:** pip

[Documentation and Usage](https://instagram-private-api.readthedocs.io/en/latest/)<br>
[GitHub and Download](https://github.com/ping/instagram_private_api)

# Other useful Instagram Tools
