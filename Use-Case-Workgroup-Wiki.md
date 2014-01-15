# Rationale for Use Cases
Use cases allow us to explain, in real world terms, how HUD HMIS XML is, or could be, used.  Use cases involve short vignettes and/or diagrams.  With these free-form descriptions, we can specify concrete requirements for designing the data exchange formats and protocols.

# Use Case Listing
A compendium of the identified use cases for HUD HMIS XML.  Feel free to add your own new use cases, improve the descriptions, or add diagrams to the use cases.

* [Data Warehousing](https://github.com/hmis-interop/xml/wiki/Use-Case-Workgroup-Wiki#data-warehousing)
* [System Migration](https://github.com/hmis-interop/xml/wiki/Use-Case-Workgroup-Wiki#system-migration)
* [Operational Data Exchange](https://github.com/hmis-interop/xml/wiki/Use-Case-Workgroup-Wiki#operational-data-exchange)
* [Report Submission](https://github.com/hmis-interop/xml/wiki/Use-Case-Workgroup-Wiki#report-submission)
* [VA HMIS Repository](https://github.com/hmis-interop/xml/wiki/Use-Case-Workgroup-Wiki#va-hmis-repository)
* [CoC Data Exchange](https://github.com/hmis-interop/xml/wiki/Use-Case-Workgroup-Wiki#coc-data-exchange)

## Data Warehousing
Possible use case description: A certain state agency has a database for generating statewide HMIS reports.  They don't have a statewide HMIS, so they need to get HMIS data from the regional CoCs.  To accomplish this, the data warehouse needs to receive HMIS XML data (among other possible input formats) from the regional CoCs.  The HMIS XML only flows into the warehouse, and receipt confirmations to the regional CoCs are all that flows back from the statewide data warehouse.
### Data Warehousing Issues
#### Processing Modes
How often is data uploaded?
* data could be batched, and cover a period of time, such as a month or year of data at a time.  Since the batches could be large, [[chunking of large XML|Chunking-Large-Files]] could be employed.
* data could be transactional, and the data warehouse would  be constantly available to collect messages

#### Complete Records
* Should there be definition as to whether it will be allowed to upload any size update, no matter how small?  That is, is there any need to define what is an atomic transaction for the purpose of data warehousing?  For synchronization purposes, there is utility in allowing simply a single date of birth to be changed, or even to revise the collection date of a date of birth. But for that, the ID of the wrapping element (Person) would also need to be sent to identify which person is being changed, so it is not valid to simply send the date of birth. But another example brought up in [[issue 18|https://github.com/hmis-interop/xml/issues/18]] describes how it is valid, yet impractical, to send an enrollment end date without a start date, since there would never be a complete enrollment record without a start date.  So, should complete records be required for data warehousing, and what are the pros and cons of this?

Pros: 
* easier to verify that incoming data always represents a complete data set

Cons: 
* small changes can't be made to correct errors, makes updates, synchronize, etc.
* data completeness can be assessed with data quality reports 

#### Synchronization Locking
* Is there a need to communicate that records are locked from synchronization after a reporting year is closed? 

#### Replace or Modify on Upload
How is the new data incorporated into the warehouse?
* replace all preexisting data on upload of a new batch for a given period
* incremental uploads which add to or change what already has been uploaded.  This requires synchronization and record matching

#### Obfuscation of Client Identifiers, since the data is being aggregated only for reporting purposes
* Should only hashed (one-way encryption) personal identifiers be used for warehousing?  The current XML format supports this, but a data warehousing usage specification could make this a more clear and standardized practice.

#### Receipt Confirmation
* Should there be a simple protocol for web uploads, so the receiving system can confirm to the sending system that the data has been successfully received and validated?  This could involve using a very simple set of existing [[HTTP return codes|http://en.wikipedia.org/wiki/List_of_HTTP_status_codes]] and validation messages.
  * 202 = accepted/success with message "valid XML"
  * 500 = receiving server (data warehouse) had any type error.  Specific error stated in message
  * 422 = unprocessable: XML received successfully, but there was a validation error, specific validation error message accompanies it
  * 400 = sending client used bad syntax or tried to do something not allowed

## System Migration
Possible use case description: A customer needs to change HMIS systems.  All possible data from the legacy system needs to be imported into the new system.  The legacy system will generate HUD XML of as much data that can be mapped to HMIS XML as possible.  The importing system will parse the generated 

### System Migration Issues
* chunking large files - Sometimes a system export migration data set can be very large, especially if the community had been using a particular system for a long period of time.  If most or all of this collected data is exported in a single file, the resulting single file export could be many gigabytes in size, which could be difficult or slow to process by the receiving system.  More on this [[here|Chunking-Large-Files]]
  *  could we establish an optional data element which specifies which in a series of a set of chunked filed it is?  That way, the receiving system could know to merge all the records somehow in memory or in a database for parsing.
* what are the minimal expectations for a system migration export?
  * what level of detail should it contain?  Enrollments, demographics, service events, releases of information… ?
    * all transactional history?  or just a condensed version with just the latest values for a client?
    * log files (access logs by users, reports run,etc.)?
  * how far back should the data go?
  * should chunking be required for large data sets?
  * Complete Records.  Is there any need to define what is an atomic transaction for the purpose of system migration?  For example, issue 18 describes how it is valid, yet impractical, to send an enrollment end date without a start date, since there would never be a complete enrollment record without a start date. So, should complete records be required for system migration?  What are considered complete records sets for each of the element types, such as an enrollment?  If system migrations involve all transactions, could, say, all recorded end dates be transmitted, or just the final end date that actually happened?  This could affect the cardinality.

## Operational Data Exchange
Possible use case description #1: Synchronization: One HMIS provider agency both sends and receives updated real-time client information to the community HMIS.  If a record is added or changed to either system, for that provider, a message is sent to the other system, so they stay synchronized for that subset of all HMIS records.

Possible use case description #2: Referral: An non-HMIS participating agency sends a client referral to a provider which directly uses the HMIS.  The referral is formatted as HMIS XML, and the receiving HMIS sends a confirmation of acceptance of the referral.  Referral fulfillment tracking communication could subsequently occur.

### Operational Data Exchange Issues
#### record synchronization 
* mobile devices to server 
  1. offline/asynchronous
  1. synchronous

## Report Submission
HUD XML is used to convey only the data needed to generate a report for submission (for example, similar to how AHAR XML is used to submit a report to HUD HDX, except the report cell values are not data elements and must be calculated instead).  As in: "this data comprises everything you need to generate an APR report, and nothing more nor less".

Possible use case description: An HMIS participating agency has an agreement with the HMIS lead agency to send client level information, so the lead agency can generate their CoC APR report.  The HMIS participating agency will submit HMIS XML to the lead agency on a quarterly basis.  The XML will contain only the data elements associated with the report, and only final, pertinent data; no historical transactions which are superseded by other data.  The lead agency imports this XML into their HMIS database, and runs the CoC-wide APR report.
### Report Submission Issues
* Complete Records.  Is there any need to define what is an atomic transaction for the purpose of report submission?  For example, issue 18 describes how it is valid, yet impractical, to send an enrollment end date without a start date, since there would never be a complete enrollment record without a start date. So, should complete records be required for report submission?  What are considered complete records sets for each of the element types, such as an enrollment?

## VA HMIS Repository
Use case description:  VA's Supportive Services for Veteran Families (SSVF) program funds combined Prevention and RRH projects.  318 grantees are required by VA to participate in local HMIS implementations; they are also required to export client-level data on a monthly basis and upload it to the VA's HMIS Repository.  Reporting on client-level data is generated by VA based on uploaded data.

### Repository Notes
* Data exchange formats have facilitated HMIS participation by SSVF grantees because they meet VA need for client-level data and VA desire to participate in HMIS without requiring double data entry.
* The Repository receives more than 450 separate uploads of data each month generated by/from 18 different HMIS applications and is currently the most common utilization of the HMIS data exchange formats.
* The Repository currently accepts either XML or CSV uploads.
* Acceptance of data is subject to data quality checks.
* XML is parsed into CSV-like format before data quality checks occur.
* Disparities between XML / CSV / HMIS Data Standards create some data quality issues / make it difficult to identify them.
* All data for the grant year is uploaded each month and replaces previous uploads.
* This assumes that the export process is able to filter data by date range based on entry / exit dates.  Where an export process is not able to filter in this way, the Repository can accept all program data from the beginning of time.

## CoC Data Exchange
Use case description:  Projects operating in more than one CoC have historically been required to participate in each CoC's HMIS implementation.  The requirement was not enforced, however, and given that some grants cover more than 20 CoCs, the time/cost burden made it impractical.  HUD's current intent is to alter the project descriptor data element for the CoC Code to permit the identification of as many CoCs as applicable in order to allow these projects to participate in a single HMIS.  Enrollments (for projects operating in multiple CoCs) will be linked to a particular CoC, enabling the HMIS to filter reports such that only data for the appropriate CoC is included and to export data for other CoCs.

### CoC Data Exchange Notes
* The CoCCode data element would need a maxoccurs of unbounded to accommodate the data standards change.
* The CSV does not currently include the CoCCode.
* A single mandated data exchange format would facilitate this process.
* Export processes would have to be able to filter data by CoC.
* None of the protocols associated with this kind of data exchange have been established.



