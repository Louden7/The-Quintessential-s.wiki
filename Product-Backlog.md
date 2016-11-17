Contains the most up-to-date revision of the product backlog. Describes all features and functionality the final product must provide.

    ###Table of Contents###
    * [Product Backlog](Product Backlog)
    * [Create/Edit Ballots](#createedit-ballots)
    * [Students](#students)
    * [Candidates](#candidates)
    * [Administrative Functions](#administrative-functions)
    * [Data Access](#data-access)
    * [Interfaces](#interfaces)

##Create/Edit Ballots##
   1. List of Candidates and offices they are running for.
   2. Add Candidate / Referendum
      1. Candidate
         1. Set Elective Office
         2. Set Party (If Applicable)
      1. Referendum
         1. Set Title
         2. Set Description
         3. Set Choices
   1. Set polling period.
      1. Period of Time that the students may cast a ballot.

##Students##
   1. Display Elections
      1. Elections Currently Polling
      2. Upcoming Elections
   1. Cast a Ballot
      1. Select Candidates
         1. Only one vote per race
      1. Cast
         1. Once cast, all choices are final.
         2. One ballot per student per election.
   1. Display Results
      1. Winning Candidate Name
      2. Per Candidate:
         1. Candidate Name
         2. Vote Percentages
         3. Vote Count

##Candidates##
   1. Campaign
      1. Completely Separate Web-Page that does not interfere with the polling area of the website for elections.
      2. Allows for a candidate to have a link to a bio of their policies before the student enters the page containing the ballot to cast their vote. 

##Administrative Functions##
   1. Create Demographic Charts
      1. Choose Demographic Type
         1. Race, Gender, Etc
      1. Retrieve Data from Admissions & Records
      2. Generate Demographic Charts
   1. Ban a Candidate
      1. Lookup Candidate By Name Or ID
         1. Display Candidate
         2. Display Participating Elections
         3. Blacklist Candidate ID from current & future elections
   1. Ban a student after he/she has submitted their ballot
      1. Look-up Student by Name Or ID
         1. Display Student Info (Name, etc)
         2. Contains no info about WHO they voted for
         3. Blacklist Academic ID in login system.
   1. Add / Remove Chief Election Officer
      1. Add
         1. Type ID of Student/Faculty Member
         2. Confirmation Page
         3. ID is attached in database to election as Chief Election Officer
   1. Certify the Election
      1. Checkmark to mark election in database as certified.
      2.  Allows Election Polls to open at designated time.
      3. If Not Certified, Polls will not open.

##Data Access##
   1. Recount data after poll has ended
      1. Confirmation Page
      2. Recount will be performed against database listing of votes and results will be displayed
   1. Store Results
      1. Every Casted Vote Stored inside server database
   1. Backup
      1. Select Election(s)
         1. Exports Related Objects Per Election
            1. Ballots
            2. Votes
            3. Candidates
            4. Students
            5. Chief Election Officer
      1. Full File Dump
         1. File backup of entire server database
         2. Can be used to completely recover database
   1. Restore
      1. File Explorer Prompt
         1. Uploads File To Server
         2. Data is parsed into database.

##Interfaces##
   1. User Authentication
      1. University Universal ID System
         1. Front-end Login Page
            1. Login with Academic ID and password
            2. Page will Provide Cookie for Identification
            3. Once verified, user will be re-directed to election site.
      1. Admissions & Records
         1. Provide info on whether a student is currently enrolled
         2. Provide Demographic information for chart generation.
   1. Data Storage
      1. Persistent Storage
         1. Server Database System
      1. Export/Import
         1. Human Readable Format 
   1. Different internet browsers
      1. Explorer
      2. Chrome
      3. Firefox
      4. Safari