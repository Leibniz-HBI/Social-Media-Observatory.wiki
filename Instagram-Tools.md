# Instagram Tool List


Welcome to the Instagram Tools. 
This list aims to provide an overview of useful tools that can be used for research on Instagram. If you face problems or issues with one of the apps within the list, feel free to post an [Issue](https://github.com/Leibniz-HBI/Social-Media-Observatory/issues) on our repo. It helps us to maintain this list. 
## Overview

### Useful Scrapers
![Overview](https://abload.de/img/bildschirmfoto2020-01j8jev.png)

**Keys**

* _User Info_: In general, scraping number of posts, followers/followings and username. 
* _Media_: Feature includes the scraping of videos and pictures. 
* _Followers/Followings_: Allows you to download a list of all followers/followings from one or more accounts. 
* _Login Module_: The scraper can log you into an account. 
* _Posts_ and _Hashtags_: In general the function to scrape posts and seek posts for a certain hashtag. 
* _MetaData_: Includes all data other than the actual posts, user-info, media or followers. This includes location and user-ID, which is crucial to maintain a DB.

## Description

[**1. Instamancer**](https://github.com/ScriptSmith/instamancer)

> Instamancer is a new type of scraping tool that leverages Puppeteer's ability to intercept requests made by a webpage to an API.

**What can be searched for:**

* by Hashtag
* User
* Post
* ID or Tag

**What can be collected:**

* Posts by Hashtag/User
* Hashtags
* User(s) Info
* Location (By ZIP)
* Check [plugins](https://github.com/ScriptSmith/instamancer/tree/master/plugins) for more! 

**Additional Features:**

* Download images, albums and videos (URL, View count, Duration)
* Output JSON/CSV
* API response validation
* Stream files to a depot 
* Text, Timestamps, Tagged users, Accessibility captions, Like counts, Comment counts, Images 
* Location (Name, Street, Zip code, City, Region, Country)

<br>

[**2. Instaloader**](https://instaloader.github.io/)

> Instaloader is a tool to download pictures (or videos) along with their captions and other metadata from Instagram.

**What can be searched for:**

* User
* Hashtag

**What can be collected:**

* Comments (+ ID's)
* Userinfos
* Media
* Location

**Additional Features:**

* automatically detects profile name changes and renames the target directory accordingly,
* allows fine-grained customization of filters and where to store downloaded media,
* is free open source software written in Python.
<br>

[**3. Instagram Scraper**](https://github.com/rarcega/instagram-scraper)

> instagram-scraper is a command-line application written in Python that scrapes and downloads an instagram user's photos and videos. Use responsibly.

**What can be searched for:**

* Location
* User
* Comment
* Hashtag

**What can be collected:**

* Hashtags
* Userinfo
* Media of all sorts
* Location (by ID)

<br>

[**4. Instaphyte**](https://github.com/ScriptSmith/instaphyte)

> Fast and simple Instagram hashtag scraper. Instaphyte was developed as a fast and simple alternative to the Instamancer (same developer). Instaphyte can be used for exploratory analysis of hashtags and locations. For a more powerful scraper Instamancer is recommended.


**What can be searched for:**

* By Hashtag
* Username
* Location ID

**What can be collected:**

* Media 
* Feeds
<br>

[**5. Instalooter**](https://github.com/althonos/InstaLooter)

> InstaLooter is a program that can download any picture or video associated from an Instagram profile, without any API access. It can be seen as a re-implementation of the now deprecated InstaRaider developed by @akurtovic.

**What can be searched for:**

* Users
* Hashtags
* Posts

**What can be collected:**

* MEDIA ONLY scraper.

A complete documentation on InstaLooter can be found on the [Usage Site](https://instalooter.readthedocs.io/en/latest/usage.html)
<br>
<br>

[**6. Instagram Private API**](https://github.com/ping/instagram_private_api)

> A Python wrapper for the Instagram private API with no 3rd party dependencies. Supports both the app and web APIs. Hasthags, locations, users and posts can be downloaded. Access to private feeds possible, but no batch mode.
** Please Know that this application needs a API-Key from Instagram. This is not easy to acomplish. If you have one, this tool is very powerful.**

**What can be searched for:**

* Users
* Posts
* Hashtags
* Geotags

**What can be collected?:**

* All available data from Instagaram
* Only works with official API from Instagram

**Additional Features:**

* Multiple feeds, such as user feed, location feed, tag feed, popular feed
* Get post comments
<br>

## Advanced Libraries: 

The following Libraries need advanced knowledge of programming to make these applications  function. Only use these if you are a researcher who has already had programming experience within the desired programming language. You can find applications, which use python, java, php or other programming languages. **Most of these tools cannot be supported by the SMO.** However, we will be able to give you limited assistance in finding resources that could help you understand a programming language. 


[**7. PHP Instagram Scraper**](https://github.com/postaddictme/instagram-php-scraper)

> This library is based on the Instagram web version. We develop it because nowadays it is hard to get an approved Instagram application. The purpose is to support every feature that the web desktop and mobile version support. PHP Skills needed to use this.

**Features:**

* Media
* Basic Account Information
* Comments
* Hashtags
<br>

[**8. Rinstapkg**](https://github.com/eric88tchong/Rinstapkg)

> This R package connects to the Instagram API to get feed and user information or to perform basic in-app functionalities such as liking, commenting, following and blocking without the need to register for an application.

API based R-Package.  
<br>
<br>

[**9. Instagram Java Scraper**](https://github.com/postaddictme/instagram-java-scraper)

> This library is based on the Instagram web version. We develop it because nowadays it is hard to get an approved Instagram application. The purpose is to support every feature that the web desktop and mobile version support.
Java knowledge needed to use this Module. 

**Features:**

* Media
* Basic Account Information
* Comments
* Hashtags