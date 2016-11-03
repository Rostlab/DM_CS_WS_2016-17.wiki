# Dataset "SourceForge Research Data Archive"

* Proposer: Sergiu Soima - `@ssoima` - sergiu.soima@tum.de
* Votes 🗳:


## Summary

SourceForge.net is the first provider of a centralized location for free and open-source software developers to control and manage software development and offering this service for free. The platform is comparable to GitHub or Bitbucket. For research purposes, they give out a data Archive that contains the tables and attributes described in this [ER-diagram](http://www3.nd.edu/~oss/Data/ER-DiagramSourceForge_1page.pdf). The data can be queried using a web-based form that permits SQL queries. A database schema is also available


## Prediction Goals

...

## Long Description

###SourceForge.net

SourceForge.net is the world's largest Open Source software development web site, with the largest repository of Open Source code and applications available on the Internet. Owned and operated by Dice, SourceForge.net provides free services to Open Source developers. The SourceForge.net web site is database driven and the supporting database includes historic and status statistics on over 320,000 projects, over 850,000 developers' activities, and over 3.4 million registered users' activities at the project management web site. Dice has shared certain SourceForge.net data with the University of Notre Dame for the sole purpose of supporting academic and scholarly research on the Free/Open Source Software phenomenon. Dice has given Notre Dame permission to in turn share this data with other academic researchers studying the Free/Open Source Software phenomenon. More information about SourceForge can be found [here](https://sourceforge.net/about). 

### Description of Data available



SourceForge.net uses relational databases to store project management activity and statistics. There are over 100 relations (tables) in the data dumps provided to Notre Dame. Some of the data have been removed for security and privacy reasons. SourceForge.net cleanses the data of personal information and strips out all Dice specific and site functionality specific information. On a monthly basis, a complete dump of the databases (minus the data dropped for privacy and security reasons) is shared with Notre Dame. The Notre Dame researchers have built a data warehouse comprised of these monthly dumps, with each stored in a separate schema. Thus, each monthly dump is a snapshot of the status of all the SourceForge.net projects at that point in time. As of November 2005, the data warehouse was almost 300 GBytes in size, and is growing at about 25 GBytes per month. Much of the data is duplicated among the monthly dumps, but trends or changes in project activity and structure can be discovered by comparing data from the monthly dumps. Queries across the monthly schema may be used to discover when changes took place, to estimate trends in project activity and participation, or even that no activity, events or changes have taken place. To help researchers determine what data is available, an ER-diagram and the definitions of tables and views in the data warehouse are provided.

For each month, the data warehouse includes three major parts.

    The tables supporting the SourceForge.net web site, for example, the tables user, group etc..
    The tables used to store the statistics of the whole community, including daily page access, downloads etc..
    The tables with the history information on the other tables.

We suggest studying the "live" SourceForge.net site to see what kind of services are provided. This may provide hints as to what types of data might be available in the SourceForge.net data warehouse to support research into the Free/Open Source Softwar

* http://...

**Please upload to here files if you needed** A clever easy way to upload files to github is by uploading files to the github issues. This will create automatically a link to the uploaded the data, which later you can use here. Only a few file formats are allowed, like png, pdf, and other common ones. But also .zip is allowed, so basically you can upload anything. I guess there is a size limit.
