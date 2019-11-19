# Twitter Tool List


Welcome to the Twitter tools. 
This list aims to provide a overview of all useful Tools that can be used for research on Twitter. If you face problems or issues with one of the apps within the list, feel free to post an [Issue](https://github.com/Leibniz-HBI/Social-Media-Observatory/issues) on our repo. It helps us to maintain this list. 

## Overview

### Useful Scrapers
![Overview](https://abload.de/img/bildschirmfoto2019-1192k61.png)

**Keys**
* _User Info_: In general, scraping number of Posts, Followers/Followings and Username.
* _Media_: Feature includes the scraping of videos and pictures. 
* _Followers/Followings_: Allows you to download a list of all Followers/Followings from one or more accounts. 
* _Login Module_: The scraper can log you into an account. 
* _Posts_ and _Hashtags_: In general the function to scrape posts and seek posts for a certain hashtag. 
* _MetaData_: Includes all data other than the actual Posts, User Info, Media or Followers. This includes Location and User-ID, which is crucial to maintain a DB.
* _(Rest/Stream)API Based_: Determents if the svcraper uses the official Twitter-API.
* _Scheduled Data collection_: Allows you to plan and update data sets during a certain amount of time. 


[**1. Facepager**](https://github.com/strohne/Facepager)
> Windows- and MacOS-based application (no binary release for Linux), which collects public available data from JSON-based APIs.

Facepager does not require any programming skills and offers good support through a comprehensive [Wiki](https://github.com/strohne/Facepager/wiki) and [Facebook group](https://www.facebook.com/groups/facepagerusers/). It is an open-source tool that can easily be installed on a local computer. However, the tool is not very intuitive and an in-depth understanding of the APIs and end points is indispensable. The tool is therefore only recommended for researchers with strong knowledge of Twitter's API structure. A short explanation of [[Twitter's API setup]] can be found in the Wiki.

[**2. Twitter Archiving Google Sheet [TAGS]**](http://tags.hawksey.info/)

> TAGS is an easy to use and free-of-charge tool that allows users to download collections of Tweets by querying Twitter's REST API GET search/tweets endpoint. TAGS does not require the installation of any software on a local computer, but rather is an extension to Google’s spreadsheet tools, which are freely available online. The tool allows to download the last 3’200 tweets of specific accounts or to search for relevant tweets from the previous six to nine days without any programming skills. TAGS also allows to monitor tweets for a certain keyword or hashtag by automatically querying the Search API in user-defined intervals (e.g. every hour). Tweet collections are then saved in a Google spreadsheet that can be used for further analyses. TAGS also provides an explorer component that can be used to analyze and visualize the collected data right away.

Overall, the big plus of TAGS is it’s easy use and particularly the fully-automated searches that continually query the GET search/tweets endpoint without any need of programming. However, this method is to be used cautiously, as the GET search/tweets endpoint focuses on relevancy and not on completeness of data. Moreover, the codes and algorithms behind TAGS are nut fully transparent and researchers have to rely on processes that they cannot monitor, check or verify and trust the tool to report the outcomes correctly.


[**3. Digital Methods Initiative Twitter Capture and Analysis Toolset [DMI-TCAT]**](https://github.com/digitalmethodsinitiative/dmi-tcat)

> DMI-TCAT provides robust and reproducible data capture and analysis and interlinks with existing analytical software. DMI-TCAT connects to Twitter using the tmhOAuth library which allows to retrieve tweets from both the streaming API and the REST API. Captured data sets can be refined in different ways (search queries, exclusions, date range, etc.) and the resulting selections of tweets can be analyzed in various ways, mainly by outputting files in standard formats (CSV for tabular files and GEXF for network files). 

The big plus of TMI-TCAT is that it is written in PHP and organized around a MySQL database, which can run 24/7 without taking up any hard ware. However, setting up TMI-TCAT on a server requires basic programming skills. So researchers should weigh the extra implementation time this will require versus the hours of data it may save. Currently, an automated DMI-TCAT installation script is only available for Linux. Therefore DMI-TCAT has to be installed manually on Windows and Mac OS. This requires some knowledge of system administration, Apache, PHP and MySQL administration. With the automated installation script, it is relatively easy to set up DMI-TCAT on a virtual machine such as Amazon's Elastic Compute Cloud ([EC2](https://aws.amazon.com/getting-started/tutorials/launch-a-virtual-machine/?nc1=h_ls)). A respective tutorial on [[How to set-up DMI-TCAT on a virtual machine]] can be found in the Wiki.

[**4. vosonSML**](https://github.com/vosonlab/vosonSML)
> VosonSML is an R package that provides a suite of tools for collecting and analyzing public Twitter, YouTube and Reddit data.

The big plus of vosonSML is that it is allows automated/scheduled collection of public posts and that it provides easy-to-use functions as well as a [Shiny Dashboard](https://github.com/vosonlab/VOSONDash) to generate different types of networks and text analyses of the collected data. However, because vosonSML is embedded in R, the automated/scheduled collection of data takes up hardware and knowledge of the R programming language. In addition, an authenticated app is required to collect data.

[**5. Social Media Observatory - Twitter Mining and Analysis Suite [SMO-TMAS]**](https://jason-young.shinyapps.io/twitter-analysis/)

> In order to assist non-tech-savvy researchers in exploratory data analysis, a simple Shiny app was developed by the SMO team, which facilitates the collection, initial analysis and interpretation of small Twitter data sets. 
SMO-TMAS allows users to pull tweets of specified Twitter handles and tweets containing specified keywords by querying Twitter's REST API GET search/tweets endpoint and statuses/user_timeline endpoint as well as Twitter's STREAM API. The collected tweets can be downloaded as .csv file and SMO-TMAS also provides data analysis components that can be used to analyze and visualize the collected data right away. The complete source code for the app can be found in the public [SMO-TMAS repository](https://github.com/Leibniz-HBI/SMO-TMAS) with a MIT developer license.

SMO-TMAS is suitable for exploratory data analysis of small Twitter data sets (≈18,000 tweets or 3,200 user statuses). The big plus of SMO-TMAS is it’s easy use, which allows researcher without any prior computing knowledge to get first insights into Twitter data with the simple click of a button. In addition, the source code is fully transparent and available for free for customization and further development.

[**6. twarc**](https://github.com/vosonlab/vosonSML)
> twarc is a command line tool and Python library for archiving Twitter JSON data. Each tweet is represented as a JSON object that is exactly what was returned from the Twitter API. Tweets are stored as line-oriented JSON. Twarc will handle Twitter API's rate limits for you. In addition to letting you collect tweets Twarc can also help you collect users, trends and hydrate tweet ids.

Easy to use and currently one of the best Python tools to query both Twitter's [REST and STREAM API](https://github.com/Leibniz-HBI/Social-Media-Observatory/wiki/Twitter%27s-API-setup). However, twarc requires basic knowledge of the python programming language and an authenticated app to collect data.

[**7. Rtweet**](https://rtweet.info)
> A package designed to connect to Twitter's REST and stream APIs which contains a variety of easy-to-use calls to collect and organize Twitter data.

Rtweet is the only regularly updated R-package, which allows to connect both to Twitter’s REST and stream APIs. The big plus of Rtweet is that it is allows automated/scheduled collection of public posts and that it does not require an authenticated app is to collect data. However, because Rtweet is embedded in R, the automated/scheduled collection of data takes up hardware and requires knowledge of the R programming language.

[**8. Historical PowerTrack**](https://developer.twitter.com/en/docs/tweets/batch-historical/overview)
> Historical Twitter data can be purchased directly from Twitter, using the Historical PowerTrack enterprise product. The way this works is that you provide a set of query terms and other limiters and a Twitter sales rep replies with a cost estimate. Historical Twitter data was previously also available from Gnip, a data service provider purchased by Twitter. Gnip has now been folded into Twitter's Historical PowerTrack.

If there is enough research budget, Twitter as plattform provider can offer the most complete data. However, the data acquision process is intransparent and can be very expensive.