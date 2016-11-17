Latest revisions and copies of different Scenario cases for the project are displayed here:

###Table of Contents###
* [Cast a Ballot](#cast-a-ballot)

##Cast A Ballot##

**Use Case:** This allows a student currently to vote for a candidate 

**Iteration:** 2.0

**Primary Actor:** Student

**Goal in Context:** student is voting for a candidate using online election system

**Preconditions:** 

1. Student is sign in for online election and has not voted
2. Online election period is open.
3. Online election is created.

**Trigger:** Student chooses a candidate for the university election.

**Scenario:**

1. Student login by using university ID.
2. Ensure the candidates is registered in the system.
3. Ensure the student has not already voted.
4. Ensure the election system is open and are polling.
5. Store the completed ballot for processing.
6. Display the result.

**Exceptions:** 

1. Invalid student ID.
2. Student not currently enrolled
3. Student already voted.
4. Election period closed.
5. Banned candidates.

**Priority:** Mandatory

**When Available:** 1st Increment

**Frequency of Use:** Available all times during election period. 

**Channel to Actor:** online system

**Secondary Actor**: OIT, Admission & Records

**Channels to Secondary Actors:** API supplied by A&R

**Open Issues:**

N/A

**Acceptance Tests:**

1. Valid attempt
 1. Student is registered for classes, 
 2. voting period is still open 
 3. Expected output: submission message
2. Invalid attempt
 1. Student is registered for the classes, has already voted
 2. Expected output: Error Message
3. invalid attempt
 1. Student not registered for the classes 
 2. Expected output: error message
4. Invalid attempt
 1. Student registered for class, voting period is closed
 2. Expected output: error message
5. Invalid attempt
 1. Student is registered for classes
 2. voting period is still open
 3. entered invalid password to login to the system
 4. Expected output: error message
