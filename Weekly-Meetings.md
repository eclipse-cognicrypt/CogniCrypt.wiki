# Weekly meetings

## August 1st, 2017

* Date: August 1st, 2017 - 1pm
* Minute taker: @cho0thee
* Absentees: Ravi, Lisa

### Agenda
* Announcements
* Sub-group reports
* AOB

### Announcements
* the design document will be reviewed by end of August
* there's another reservation of the conference room every other Tuesday from 11am to 12pm (starting on August 8th, 2017), other than that, the room is booked until the end of the year

### TI report
* currently working on issue #41, conceptually the solution is set, it will be continued until next week, if major problems come up, splitting up to start with issue #11 is reconsidered

### UI report
* creation of prototypes is in progress
* planning on conducting a user study this month using the UI prototypes created so far
* changes to the UI that are suggested in various issues are reconsidered when user feedback about the new drafts is available (for example issues related to the advanced mode)
* current prototypes are developed in Pencil
* @kruegers: Prototypes might rather serve discussions among developers of CogniCrypt, but are hard to use for evaluation by users. An actual implementation would be more suitable to be presented to study participants.
* @kruegers: study participants with Java knowledge can be found among the students, if cryptography knowledge is needed, members of the department are willing to participate
* room bookings for studies can be done via @kruegers
* issue #25 is resolved

### CP report
* issue #40 has been revised, it is now in revision by @kruegers
* custom providers will be kept in a textfile in the repository as a start
* concerning main issue #13
  * an advanced mode does not seem to be needed
  * manual editing of files by the cryptographer is not needed
  * issue #14 is to be seen as an extension to #13
* today's work: conceptual work on integrating new providers
* signing providers for testing? implementations can be tested either way, but providers can be signed by the department supposed to be integrated at some point
* @kruegers: roadmap for differentiating between provider-based implementations and others
  * given a jar-file decide whether it contains a suitable master class for a provider
  * do a context switch in the wizard depending on whether one has been found or not
  * workflow without providers should be targeted first
* until next week: prototyping, discussion with the UI group, preparation of the implementation
* rough estimate for the implementation of a wizard for non-provider-based algorithms: 45 days

### AOB
* student assistents' work in the department
  * @CCPah
    * build server management and configuration
    * new task on user authentication (currently discontinued)
    * has ideas on merging questions into single pages
  * @anson91
    * new task on trust establishment
    * new UI widgets might arise (will be announced by @kruegers)
    * connection test in the TLS task (contains a button as a new widget)
* issue #47 (blank window)
  * details on reproduction should be gathered by the TI group

End: 1.32pm


## July 21st, 2017

* Minute taker: Ravi
* Attendees outside the SICS project group: Sneha,Patrick
* Absentees: ___


### Presentation by UI group


### Questions asked after the presentation

### Discussion about the UI group presentation

* Instead of having "Compare two"  and "Compare all" button have one compare button which allow user manually to select the algorithm they want to compare.

* Decide when intermediate UI study to be done for all the groups.

* User study tip-

 * what do you want to find out?
 * What do you want to measure?
 * Carry out the user study even its not complete to figure out what user liked.Though it is not complete.

* UI group should be up to date about the functionality of the other group functionality
* Add a wizard page giving the option to keep the default instance or they can change it.
* Reform the question in the beginner mode
* Specify somewhere in the wizard about the order in which instance list is shown
* Prepare different prototypes to select among them

## July 14th, 2017

### Template

* Minute taker: Anan
* Attendees outside the SICS project group: Sneha, Patrick

### Dates in which stefan and lisa are availability

* August 13th to September 15th Stefan is not in Paderborn
* From September 1st for 3 months lisa is unavailable

  * August 15th & 29th Lisa will handle meeting, Stefan patched in through Skype
  * August 22snd either handled by Lisa alone or cancelled
  * September 5th Stefan will try to set up a meeting
  * September 12th cancelled

### Presentation by TI Group

### Discussion about TI Group presentation

* In clafer file: take input from the user by giving options(Algorithm from JCA or custom library)  

* XSL file: For JCA algorithms  the  whole code is taken from the XSL file so user don not want to type the code.

### August meeting day fixed

* Tuesday 9 am every week.


---

## July 7th, 2017

* Minute taker: Rajiv
* Attendees outside the SICS project group: Sneha, André
* Absentees: Lisa, André

### Presentations by Ahmed and the CP group

### Discussed ideas to implement the interface for the cryptographers (for CP group)
The UI should
* accept the type of algorithm being integrated
* allow the creation of a new provider, or integration into an existing custom provider
* accept a name for the algorithm
* accept the binaries/code for the algorithm being integrated
* analyse the code, to identify the public methods based on the type of algorigthm. Save the identification
* check the existing clafer files for the type of algorithm being integrated, and update the file with the required data
* send an email out (?) [unsure who the recipient should be]

* [CP group] Please add/update any point if I missed any, or if you have any concerns.

### Split into subgroups to discuss assigned issues with Stefan.

---
