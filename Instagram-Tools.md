# Instagram Tool List


Welcome to the Instagram Tools. 
This list aims to provide an overview of useful tools that can be used for research on Instagram. If you face problems or issues with one of the apps within the list, feel free to post an [Issue](https://github.com/Leibniz-HBI/Social-Media-Observatory/issues) on our repo. It helps us to maintain this list. 
## Overview

### Useful Scrapers
![Overview](http://abload.de/img/bildschirmfoto2019-12bxkgt.png)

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

Instamancer can search by hashtag, user or even post (All by ID or actual tag)!

**What can be collected:**

Instamancer has the ability to collect posts by hashtag, user or post. Also it fetches all userdata (see bellow) while doing so. If the post/picture has a location, also this will be fetched and sorted by ZIP code and more. 

Instamancer has a variety of [plugins](https://github.com/ScriptSmith/instamancer/tree/master/plugins) that can change the behavior or the data can be fetched during the scraping process. 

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

[**2. Instaloader**](https://instaloader.github.io/)

> Instaloader is a tool to download pictures (or videos) along with their captions and other metadata from Instagram.

**What can be searched for:**

Has the ability to search by user or hashtag.

**What can be collected:**

It collects comments (+ID's), all sorts of userinfo, media of all sorts and geotags.

**Features:**

* downloads public and private profiles, hashtags, user stories, feeds and saved media,
* downloads comments, geotags and captions of each post,
* automatically detects profile name changes and renames the target directory accordingly,
* allows fine-grained customization of filters and where to store downloaded media,
* is free open source software written in Python.
<br>

[**3. Instagram Scraper**](https://github.com/rarcega/instagram-scraper)

> instagram-scraper is a command-line application written in Python that scrapes and downloads an instagram user's photos and videos. Use responsibly.

**What can be searched for:**

Instagram scraper has the ability to search by location, userprofile, comment or even hashtag.

**What can be collected:**

The scraper collects a variety of data as in: Tags, user-info, media of all sorts, location ID's, hashtags and more. 


**Features:**

* User Info
* Media
* Basic Account Information
* Comments
* Hashtags
* location ID
* Search by Location/User
<br>

[**4. Instaphyte**](https://github.com/ScriptSmith/instaphyte)

> Fast and simple Instagram hashtag scraper. Instaphyte was developed as a fast and simple alternative to the Instamancer (same developer). Instaphyte can be used for exploratory analysis of hashtags and locations. For a more powerful scraper Instamancer is recommended.


**What can be searched for:**

Has the ability to search by hashtag and username.

**What can be collected:**

Since this scraper is a lightweight version of the Instamancer. is simply downloads the media of a certain hashtag or location. very quick and reliable. 

**Features:** 

* hashtag 
* location feeds
<br>

[**5. Instalooter**](https://github.com/althonos/InstaLooter)

> InstaLooter is a program that can download any picture or video associated from an Instagram profile, without any API access. It can be seen as a re-implementation of the now deprecated InstaRaider developed by @akurtovic.

**What can be searched for:**
Instalooter has the ability to search by user, hashtag or post.

**What can be collected:**
Simple MEDIA ONLY scraper.

A complete documentation on InstaLooter can be found on the [Usage Site](https://instalooter.readthedocs.io/en/latest/usage.html)
<br>
<br>

[**6. Instagram Private API**](https://github.com/ping/instagram_private_api)

> A Python wrapper for the Instagram private API with no 3rd party dependencies. Supports both the app and web APIs. Hasthags, locations, users and posts can be downloaded. Access to private feeds possible, but no batch mode.
** Please Know that this application needs a API-Key from Instagram. This is not easy to acomplish. If you have one, this tool is very powerful.**

** What can be searched for:**

Since this tool connects to the official API of Instagram, you can search by anything. User, post, hashtag and geotags.

**What can be collected?:**

It can collect all available dat from Instagram. Again only if a official API Key from Instagram is used. 

**Features:**

* Multiple feeds, such as user feed, location feed, tag feed, popular feed
* Post a photo or video to your feed or stories
* Like/unlike posts
* Get post comments
* Post/delete comments
* Like/unlike comments
* Follow/unfollow users
<br>

## Advanced User Librarys: 

The following Librarys need advanced programming skills to make them function. Only use these if your a researcher who has already had programming experience within the desired programming language. You can find applications, which use python, java, php or other programming languages. **Most of these tools cannot be supported by the SMO.** Although we can provide resources for learning such languages.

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