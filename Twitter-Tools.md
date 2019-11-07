[**7. Digital Methods Initiative Twitter Capture and Analysis Toolset [DMI-TCAT]**](https://github.com/digitalmethodsinitiative/dmi-tcat)

> DMI-TCAT provides robust and reproducible data capture and analysis and interlinks with existing analytical software. DMI-TCAT connects to Twitter using the tmhOAuth library to retrieve tweets via both the streaming API and the REST API. This allows access to the following data:
* 1%  random sample of all tweets passing through Twitter;
* Live- tweets containing specific keywords (up to a maximum of 1% of all live tweets);
* Live-tweets from specific locations (up to a maximum of 1% of all live tweets);
* Live-tweets from a specified set of up to 5,000 users (up to a maximum of 1% of all live tweets);
* Search specific tweets up to about a week old (Keep in mind that the REST API explicitly omits an unknown percentage of tweets);
* The last 3,200 tweets of selected users; and
* Rehydration and export of tweet IDs.
Captured data sets can be refined in different ways (search queries, exclusions, date range, etc.) and the resulting selections of tweets can be analyzed in various ways, mainly by outputting files in standard formats (CSV for tabular files and GEXF for network files). 

The big plus of TMI-TCAT is that it is written in PHP and organized around a MySQL database, which can run 24/7 without taking up any hard ware. However, setting up TMI-TCAT on a server requires basic programming skills. So researchers should weigh the extra implementation time this will require versus the hours of data it may save. Currently, an automated DMI-TCAT installation script is only available for Linux. Therefore DMI-TCAT has to be installed manually on Windows and Mac OS. This requires some knowledge of system administration, Apache, PHP and MySQL administration. With the automated installation script, it is relatively easy to set up DMI-TCAT on a virtual machine such as Amazon EC2. A respective tutorial can be found in the [Wiki](https://github.com/Leibniz-HBI/Social-Media-Observatory/wiki/How-to-scrape-Twitter-data-using-DMI-TCAT).

[**8. Twitter Archiving Google Sheet [TAGS]**](http://tags.hawksey.info/)

> TAGS is an easy to use and free-of-charge tool that allows users to download collections of Tweets by querying Twitter's REST API GET search/tweets endpoint. TAGS does not require the installation of any software on a local computer, but rather is an extension to Google’s spreadsheet tools, which are freely available online. The tool allows to download the last 3’200 tweets of specific accounts or to search for relevant tweets from the previous six to nine days without any programming skills. TAGS also allows to monitor tweets for a certain keyword or hashtag by automatically querying the Search API in user-defined intervals (e.g. every hour). Tweet collections are then saved in a Google spreadsheet that can be used for further analyses. TAGS also provides an explorer component that can be used to analyze and visualize the collected data right away.

Overall, the big plus of TAGS is it’s easy use and particularly the fully-automated searches that continually query the GET search/tweets endpoint without any need of programming. However, this method is to be used cautiously, as the GET search/tweets endpoint focuses on relevancy and not on completeness of data. Moreover, the codes and algorithms behind TAGS are nut fully transparent and researchers have to rely on processes that they cannot monitor, check or verify and trust the tool to report the outcomes correctly.

[**9. Social Media Observatory - Twitter Mining and Analysis Suite [SMO-TMAS]**](https://jason-young.shinyapps.io/twitter-analysis/)

> In order to assist non-tech-savvy researchers in exploratory data analysis, a simple Shiny app was developed by the SMO team, which facilitates the collection, initial analysis and interpretation of small Twitter data sets. 
SMO-TMAS allows users to pull tweets of specified Twitter handles and tweets containing specified keywords by querying Twitter's REST API GET search/tweets endpoint and statuses/user_timeline endpoint as well as Twitter's STREAM API. The collected tweets can be downloaded as .csv file and SMO-TMAS also provides data analysis components that can be used to analyze and visualize the collected data right away. The complete source code for the app can be found in the public [SMO-TMAS repository](https://github.com/Leibniz-HBI/SMO-TMAS) with a MIT developer license.

SMO-TMAS is suitable for exploratory data analysis of small Twitter data sets (≈18,000 tweets or 3,200 user statuses). The big plus of SMO-TMAS is it’s easy use, which allows researcher without any prior computing knowledge to get first insights into Twitter data with the simple click of a button. In addition, the source code is fully transparent and available for free for customization and further development.