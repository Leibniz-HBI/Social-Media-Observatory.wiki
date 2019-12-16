# Instagram Tool List


Welcome to the Instagram Tools. 
This list aims to provide an overview of useful Tools that can be used for research on Instagram. If you face problems or issues with one of the apps within the list, feel free to post an [Issue](https://github.com/Leibniz-HBI/Social-Media-Observatory/issues) on our repo. It helps us to maintain this list. 
## Overview

### Useful Scrapers
![Overview](http://abload.de/img/bildschirmfoto2019-12gojdu.png)

**Keys**

* _User Info_: In general, scraping number of Posts, Followers/Followings and Username. 
* _Media_: Feature includes the scraping of videos and pictures. 
* _Followers/Followings_: Allows you to download a list of all Followers/Followings from one or more accounts. 
* _Login Module_: The scraper can log you into an account. 
* _Posts_ and _Hashtags_: In general the function to scrape posts and seek posts for a certain hashtag. 
* _MetaData_: Includes all data other than the actual Posts, User Info, Media or Followers. This includes Location and User-ID, which is crucial to maintain a DB.

## Description

[**1. Instamancer**](https://github.com/ScriptSmith/instamancer)

> Instamancer is a new type of scraping tool that leverages Puppeteer's ability to intercept requests made by a webpage to an API.

**What can be searched for:**

Instamancer can search by Hashtag, User or even Post (All by ID or actual Tag)!

**What can be collected:**

Instamancer has the ability to collect posts by hashtah, user or post. Also it fetches all Userdata (see bellow) while doing so. If the Post/Picture has a Location, also this will be fetched and sorted by ZIP code and more. 

Instamancer has a variety of [Plugins](https://github.com/ScriptSmith/instamancer/tree/master/plugins) that can change the behavior or data than can be fetched during the scraping process. 

**Features:** 
* hashtags, users posts and individual posts
* Download images, albums and videos
* Output JSON/CSV
* Batch scraping
* Search hashtags
* users and locations
* API response validation
* Stream files to depot 

**Metadata:** 
* Text, Timestamps, Tagged users, Accessibility captions, Like counts, Comment counts, Images 
* (Thumbnails, Dimensions, URLs)
* Videos (URL, View count, Duration)
* Comments (Timestamp, Text, Like count, User)
* User (Username, Full name, Profile picture, Profile privacy)
* Location (Name, Street, Zip code, City, Region, Country)
* Sponsored status, Gating information
* Fact checking information
<br>

[**2. Instagrab**](https://github.com/pwikstrom/instagrab)

> Instagrab is a bot that mimics the behaviour of a human user and collects Instagram media objects and metadata without requiring access to the Instagram API. Note that this is fairly small-scale and focused data collection.

“Instagrab” is a research tool developed for collecting and processing Instagram posts without access to the Instagram Web API. Instagrab allows automated/scheduled collection of Instagram posts (including media, comments, caption, user activity).
<br>
<br>

[**3. Instaloader**](https://instaloader.github.io/)

> Instaloader is a tool to download pictures (or videos) along with their captions and other metadata from Instagram.

**Features:**

* downloads public and private profiles, hashtags, user stories, feeds and saved media,
* downloads comments, geotags and captions of each post,
* automatically detects profile name changes and renames the target directory accordingly,
* allows fine-grained customization of filters and where to store downloaded media,
* is free open source software written in Python.
<br>

[**4. Instagram Scraper**](https://github.com/rarcega/instagram-scraper)

> instagram-scraper is a command-line application written in Python that scrapes and downloads an instagram user's photos and videos. Use responsibly.

**Features:**

* User Info
* Media
* Basic Account Information
* Comments
* Hashtags
* location ID
* Search by Location/User
<br>

[**5 Instaphyte**](https://github.com/ScriptSmith/instaphyte)

> Fast and simple Instagram hashtag scraper. Instaphyte was developed as a fast and simple alternative to Instamencer (same developer). Instaphyte can be used for exploratory analysis of hashtags and locations. For a more powerful scraper Instamancer is recommended.

**Features:** 

* hashtag 
* location feeds
<br>

[**6. Instalooter**](https://github.com/althonos/InstaLooter)

> InstaLooter is a program that can download any picture or video associated from an Instagram profile, without any API access. It can be seen as a re-implementation of the now deprecated InstaRaider developed by @akurtovic.

A complete documentation on InstaLooter can be found on the [Usage Site](https://instalooter.readthedocs.io/en/latest/usage.html)
<br>
<br>

[**7. Instagram Private API**](https://github.com/ping/instagram_private_api)

> A Python wrapper for the Instagram private API with no 3rd party dependencies. Supports both the app and web APIs. Hasthags, locations, users and posts can be downloaded. Access to private feeds possible, but no batch mode.

**Features:**

* Multiple feeds, such as user feed, location feed, tag feed, popular feed
* Post a photo or video to your feed or stories
* Like/unlike posts
* Get post comments
* Post/delete comments
* Like/unlike comments
* Follow/unfollow users
<br>

[**8. PHP Instagram Scraper**](https://github.com/postaddictme/instagram-php-scraper)

> This library is based on the Instagram web version. We develop it because nowadays it is hard to get an approved Instagram application. The purpose is to support every feature that the web desktop and mobile version support.

**Features:**

* Media
* Basic Account Information
* Comments
* Hashtags
<br>

[**9. Rinstapkg**](https://github.com/eric88tchong/Rinstapkg)

> This R package connects to the Instagram API to get feed and user information or to perform basic in-app functionalities such as liking, commenting, following and blocking without the need to register for an application.

API based R-Package.  
<br>
<br>

