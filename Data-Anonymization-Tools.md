# Data Anonymization Tools
Data privacy is very important for those who especially work in industries like social media, healthcare, retail or financial sectors However, personal data in the wrong hand can jeopardize the security of individuals. To protect personal data from the wrong hand the concept of data anonymization was introduced. data anonymization is a process of altering identifiable data such as like name, gender, age, or other personal information by replacing it with sets of data that can nearly impossible to trace back to its origin.
A good data anonymizer should have certain requirements to follow. In our case firstly we look for an open-source anonymizer. Also, we prioritize the tools which required fewer programming skills and have a GUI or interactive dashboard. Also, It’s a good practice to use the GDPR compliant tools. GDPR is general data protection regulations that ensure the protection of personal data and privacies of EU citizens.

# [ARX ](https://arx.deidentifier.org/)

ARX is open-source software for data anonymization. it supports data transformations in a way that ensures user-specific privacy and controls statistical disclosure. this software helps to mitigate attacks regarding privacy breaches. using ARX we can easily remove direct identifiers such as name or phone number or other personal information which can be used for the cyber attack. An indirect identifier is used to replace the direct identifier from the data sets. ARX also supports various methods of protecting sensitive data.

## Basic Features :

- Open source and also works both in Windows and macOS
- Supports popular models for protecting data such as syntactic privacy model( [K-anonymity](https://en.wikipedia.org/wiki/K-anonymity), [l-diversity](https://en.wikipedia.org/wiki/L-diversity), [t-closeness](https://en.wikipedia.org/wiki/T-closeness), etc.), Statistical privacy model, and semantic privacy model.
- Dedicated GUI which can be used for data visualization 
- Able to handle large data sets.
- Extract data from CSV, Excel, and DBMS.
- Use extensively java developer support.

# [Amnesia](https://amnesia.openaire.eu/)

 Amnesia is also an open-source data anonymization tool. it supports K-anonymity and km-anonymity. the online version of [the editor](https://amnesia.openaire.eu/amnesia/) can be used without installing anything on the computer. The basic idea is to load the original datasets first then anonymize the datasets which can be store locally. Amnesia works in five steps datasets, hierarchy, algorithms, solution graphs, and lastly anonymized datasets.

## Basic Features :

- Amnesia is GDPR compliant.
- Offers k-anonymity and km-anonymity
- Build-in GUI and Online dashboard(However, Using JavaScript tools is ok locally. But remotely it is considered unsafe. ) 

# [Anonimatron](https://realrolfje.github.io/anonimatron)

Another open-source data pseudonymized which can be used to anonymize data in order to perform a test or find a bug in the data outside of the client environment. It can anonymize emails, names, ID. Anonimatron can also anonymize databases. 

## Basic Features :

- GDPR Test compliant.
- Open-source 
- Anonymize databases like Oracle, PostgreSQL, MySQL
-  Can generate fake email's, names, or ID's
- Supported by the multi-platform such as like Windows, macOS or Linux