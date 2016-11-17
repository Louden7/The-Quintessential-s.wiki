Latest revisions and copies of different Scenario cases for the project are displayed here:

##Scenario - Cast A Ballot##

(1)	Use Case: 
(a)	This allows a student currently to vote for a candidate 
(2)	Iteration: 2.0
(3)	Primary Actor: 
(a)	Student
(4)	Goal in Context:
(a)	student is voting for a candidate using online election system
(5)	Precondition:
(a)	Student is sign in for online election and has not voted (b) Online election period is open.
(c) Online election is created.
(6)	Trigger: 
(a)	Student chooses a candidate for the university election.
(7)	Scenario:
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
