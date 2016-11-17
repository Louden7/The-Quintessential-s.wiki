Latest revisions and copies of different Scenario cases for the project are displayed here:

##Scenario - Cast A Ballot##

**Use Case:** This allows a student currently to vote for a candidate 

**Iteration:** 2.0

**Primary Actor:** Student

**Goal in Context:** student is voting for a candidate using online election system

**Preconditions:** 

**1.** Student is sign in for online election and has not voted

**2.** Online election period is open.

**3.** Online election is created.

**Trigger:** Student chooses a candidate for the university election.

**Scenario:**
(a)	Student login by using university ID.
(b)	Ensure the candidates is registered in the system.
(c)	Ensure the student has not already voted.
(d)	Ensure the election system is open and are polling.
(e)	Store the completed ballot for processing.
(f)	Display the result.
(8)	Exceptions: 
(a)	Invalid student ID. (b) Student not currently enrolled (c) Student already voted.
(d)	Election period closed.
(e)	Banned candidates.
(9)	Priority: 
(10)When Available: 
(a)	1st Increment
(11)Frequency of Use: 
(a) Available all times during election period. 
(12)Channel to Actor: (a) online system
(13)Secondary Actor: 
(a) OIT, Admission & Records
(14)Channels to Secondary Actors: 
(a) API supplied by A&R
(15)Open Issues:
(a) None
(16)Acceptance Tests:
(a) Valid attempt
i)	Student is registered for classes, voting period is still open ii)	Expected output: submission message
(b)	Invalid attempt
i)	Student is registered for the classes, has already voted
ii)	Expected output: Error Message
(c) invalid attempt
i)	Student not registered for the classes ii)	Expected output: error message
(d) Invalid attempt
i)	Student registered for class, voting period is closed ii)	Expected output: error message
(e) Invalid attempt
i)	Student is registered for classes, voting period is still open, entered invalid password to login to the system
ii)	Expected output: error message
