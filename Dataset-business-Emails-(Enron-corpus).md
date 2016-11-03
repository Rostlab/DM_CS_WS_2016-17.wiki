# Dataset business Emails (Enron corpus)

* Proposer: Aser Abdelrahman - @aserhany - aser.abdelrahman@tum.de
* Votes:
  1. 🙋 

## Summary

Around 215.3 Billion emails [1] are sent/received every day, leaving many users, especially in businesses, confronted with the question about which mails they should read first, or even read at all. While searching for a large real database of business mails suitable for the prediction goals listed below, the Enron Email dataset happens to be a very good candidate for the job. It contains data from around 150 users, mostly senior management of Enron, organized into folders. The dataset comprises around 0.5 Million emails (1.7 GB). The data was made public by the Federal Energy Regulatory Commission in the united states during its investigation, after Enron went bankrupt due to corruption.

## Prediction Goals

* How important is a particular business email?
* Would the sender expect a reply? If yes, how long would it take?
* Discover interesting patterns in business mails.
* Email classification: e.g. Importance, escalation, alerts.

## Long Description

### 1 - Dataset Description:

* Emails in text format including standard email meta data
* Email folders for each of the 150 users (e.g.)
* Email example: 

### 2 - Possible features:
* Email's length
* Subject's length
* Number of attachments
* Number of recipients (To, CC, BCC)
* Folders (e.g. deleted mails)
* Sending time, day (e.g. consider holidays)
* In case of a replies: time to reply
* Check for particular key words in subject and email (e.g. „important“, „urgent“, Names mentioned)
* Making use of threads
* Tags: e.g. highly important
* Specific characters in mails (e.g. “!”, “?”, “@”)
* Mail fonts
* Smiley faces
* Frequency of received emails from particular mail address
* Frequency of sent emails from particular mail address 
* ...

## Sources
* http://www.radicati.com/wp/wp-content/uploads/2015/02/Email-Statistics-Report-2015-2019-Executive-Summary.pdf

## Data:


**Please upload to here files if you needed** A clever easy way to upload files to github is by uploading files to the github issues. This will create automatically a link to the uploaded the data, which later you can use here. Only a few file formats are allowed, like png, pdf, and other common ones. But also .zip is allowed, so basically you can upload anything. I guess there is a size limit.
