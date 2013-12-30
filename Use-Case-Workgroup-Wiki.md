# Rationale for Use Cases

Use cases allow us to explain, in real world terms, how HUD HMIS XML is or could be used.  Use cases involve short vignettes and/or diagrams.  With these free-form descriptions, we can specify concrete requirements for designing the data exchange formats and protocols.

# Use Case Listing
A compendium of the identified use cases for HUD HMIS XML.  Feel free to add your own new use cases, improve the descriptions, or add diagrams to the use cases.

## Data Warehousing
A reporting database receives XML data 
* data could be batched, and cover a period of time, such as a month or year.
* data could be transactional, and the data warehouse is constantly available to collect messages
* replace all preexisting data on upload of a new batch
* incremental uploads which add to or change what already has been uploaded

## System Migration
* chunking large files - Sometimes a system export migration data set can be very large, especially if the community had been using a particular system for a long period of time.  If most or all of this collected data is exported in a single file, the resulting single file export could be many gigabytes in size, which could be difficult or slow to process by the receiving system.
* what are the minimal expectations for a system migration export?
  * what level of detail should it contain
    * all transactional history?  or just a condensed version with just the latest values for a client?
    * log files (access, etc.)?
  * how far back should the data go?

## Operational Data Exchange

### client referrals from one system (HMIS or otherwise) to another

### record synchronization 

* mobile devices to server 
  1. offline/asynchronous
  1. synchronous

## Report Submission

A report for submission (for example, how AHAR XML is used to submit a report to HUD HDX).  As in "this data comprises everything you need for an APR report, and nothing more nor less".
