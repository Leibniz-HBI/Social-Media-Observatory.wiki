The Digital Methods Initiative Twitter Capture and Analysis Toolset [[DMI-TCAT](https://github.com/digitalmethodsinitiative/dmi-tcat)] is a set of tools to retrieve and collect tweets from Twitter and to analyze them in various ways. It is written mostly in PHP and runs in a webserver (LAMP) environment. 

DMI-TCAT was developed by the Digital Methods Initiative, which is one of Europe's leading Internet Studies research groups. Comprised of new media researchers and PhD candidates, it designs methods and tools for repurposing online devices and platforms for research into social and political issues ([Digital Methods Initiative 2018](https://wiki.digitalmethods.net/Dmi/DmiAbout)). 

DMI-TCAT provides robust and reproducible data capture and analysis, and interlinks with existing analytical software. Captured data sets can be refined in different ways (search queries, exclusions, date range, etc.) and the resulting selections of tweets can be analyzed in various ways, mainly by outputting files in standard formats (CSV for tabular files and GEXF for network files) [(DMI-TCAT 2016)](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki).

The big plus of TMI-TCAT is that it is organized around a MySQL database, which can run 24/7 without taking up any hard ware. However, setting up TMI-TCAT on a server requires basic programming skills. So researchers should weigh the extra implementation time this will require versus the hours of data it may save. 

## DMI-TCAT set up and authentification
Currently, an automated DMI-TCAT installation script is only available for Linux. Therefore DMI-TCAT has to be installed manually on Windows and Mac OS. This requires some knowledge of system administration, Apache, PHP and MySQL administration. The following example will show how to set up DMI-TCAT on a virtual machine, such as Amazon EC2 instances.

1) Server setup

To start off, an Amazon web server has to be set up at www.aws.amazon.com. It is important to use Linux
Ubuntu 16.04 in order that the automated installation script runs properly. Also the virtual machine has to be password protected and incoming HTTP connections have to be allowed.

The following lines can be run in the terminal:
```{r eval=FALSE, include=TRUE}
chmod 400 ~/.ssh/Customized_Network_Key.pem
ssh -i ~/.ssh/Customized_Network_Key.pem ubuntu@ec2-customized_IP_adress.us-east-2.compute.amazonaws.com
# Chmod 400 protects the network key
# Connect to the web server
```

2) Download the DMI-TCAT script and make it executable

The DMI-TCAT script can be downloaded at https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/Installation-Guide.
Afterwards, Curl has to be downloaded to install the DMI-TCAT script. Curl can be installed with the following lines:
```{r eval=FALSE, include=TRUE}
sudo apt-get install curl
curl -O "https://raw.githubusercontent.com/digitalmethodsinitiative/dmi-tcat/master/helpers/tcat-install-linux.sh"
```
Next, the DMI-TCAT script has to be made executable using the following coding line:
```{r eval=FALSE, include=TRUE}
chmod a+x tcat-install-linux.sh
```

3) Run the install script

The script can be run in interactive mode, where it prompts the user for the parameters it needs with the following lines:
```{r eval=FALSE, include=TRUE}
sudo ./tcat-install-linux.sh
# Code must be run with root privileges. The sudo command can do this.
```

The script will then prompt for the following information:
* Twitter API consumer key;
* Twitter API consumer secret;
* Twitter API user token;
* Twitter API user secret;
* Mode of tweet capture to perform (phrases/keywords, follow users, or 1% sample);
* Whether to expand URLs in tweets or not;
* The name of the server;
* Whether to allow TCAT to automatically upgrade itself or not; and
* Other advanced parameters (the default values were used for this example).

The name of the server is very important. It will be the name of the machine in the URL used to access the TCAT Web pages. It must be the host name or IP address of the machine TCAT is being installed on.

The script will confirm the parameters before proceeding with the install. If the values are incorrect, answer "n" to edit the values. Answer "y" to start the installation process.

## Download Twitter data
DMI-TCAT has two main interfaces to download data: the query manager (youserver.tld/capture/) and the analysis interface (yourserver.tld/analysis/). Both interfaces are accessible via the web. The tool connects to Twitter using the tmhOAuth library to retrieve tweets via both the streaming API and the REST API. This allows to
* capture a one percent random sample of all tweets passing through Twitter.
* track tweets containing specific keywords in real-time. 
* track tweets from specific locations in real-time.
* follow tweets from a specified set of up to 5000 users
* search for tweets up to about a week old. (Keep in mind that the REST API explicitly omits an unknown percentage of tweets).
* get the last 3200 tweets for each user in a set
* reconstruct a dataset from a list of ids and export such a list

Data retrieving is controlled in regular intervals by a cron scheduling supervisor script, which checks whether the capturing processes are running and restarts them if necessary[(DMI-TCAT 2016)](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki). Data can be downloaded in a .csv or .tsv file by assessing the analysis interface. In addition the analysis interface offers numerous build in analysis tools such Tweet statistics and activity metrics as well as exports for network graphs, which can be opened in programms such as Gephi.
