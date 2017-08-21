# Weekly meetings

## August 15th, 2017

* Date: August 15th, 2017 - 6.20pm
* Minute taker: @ahmed-bt
* Absentees: @RaviShaw143, @singh-tarandeep, @sushmi21
* Remote: @kruegers

### Agenda
* Announcements
* Sub-group reports

### Announcements
* No meeting next week
* If needed, request Lisa for a meeting

### TI report
* Tasks are already decomposed and added to github, but it looks like it was not a good idea. For this reason, everything is migrated to gitlab for now
* Is it okay if the issues made in github be deleted ? 
* @kruegers: you can only close them
* highlight issues will be kept in Github
* It would be wasting of time, if issues will be migrated back to github in another repository
* @kruegers: Kepp the high-level issues in the github repository, close the very granular ones, and for code reference the issue in your commit message. 
* First milestone: Create all the models and classes + paper prototypes
* Second milestone: Create all the views and link them to the model : in September 
* @kruegers: 
* - if you will have to share some documentation, then I would rather go with extra repository like CP is going.
* 
* From September until January/February the subgroup will focus on the business logic
* @kruegers: Patrick has reviewed your issue, and I will review it it the following days. 

### UI report
* 2 Situation will be given to the user 
* The user will be allowed to use the google set
* By next week, 3 user studies will be finished
* @Lisa: 
* - Finding out someone who's confused might help you to have more accurate results just by being there.
* - will review the protocol 
* - The current plan is very fine
* Next Saturday is the first user study

### CP report
* e2 guidelines have been mentioned, what are they about?
  * @kruegers: They are recommendations for crypto experts on how to prevent side-channel attacks and so on. Most likely they will be provided as text files which means that if the CP group has to implement an interface to display those guidelines, it will probably just show text.
* the group created a public GitHub repository
  * @kruegers: Private ones can be created within CrossingTUD. The CP group's repository will be moved there.
* studying implementation of new cryptographic primitives
* milestone: dealing with symmetric encryption (either this or next month)
* @kruegers: Don't spend too much time on mock-ups. Begin implementing. Only then, constructive feedback can be given.
* first milestone: creation of the CP group-specific wizard
* @kruegers: What will be done until next week?
  * create Java packages
  * create the wizard
  * collect further questions
* @kruegers: The new wizard should be pointed to (by a button, for example) from CogniCrypt's main wizard ("Integrating a cryptographic component"). There, a user should be able to decide between a new task or primitive.

## August 8th, 2017

* Date: August 8th, 2017 - 1pm
* Minute taker: @manakan-anusha
* Absentees: Ravi

### Agenda
* Announcements
* Sub-group reports

### Announcements
* Meeting timing next week(15-08-2017)-Skype meeting-6pm by stefan.
* White board- Email sent by the mentor
### TI report
* Created a new container page,hardcoded the json files,match the containment.Changing few validations.
* @kruegers:If the next page is sequential, why do you need a next id on the page
* @rajiv: Good question
* @kruegers: The next ID automatically links to the next page. We still need something.
* @cho0thee: In case we have a merge point later, the page movement would not be sequential, and the next page id needs to be saved
* @rajiv: Reviews on design Document
   * No formalization on exactly what we should do.
* @lisa: Reviews on the Design Document
   * No need of much details in the Design Document.
   * Check whether the goals are in scope.
   * Decision on one main goal.For example the creation of stub for c/c++(CP group responsibility) is a huge task.
   * Milestones where not defined in the document.
   * Decision on empty milestones,monthly presentations.
   * Only smaller objectives defined ,defining a set of clear milestones.
* @rajiv: Rethinking of the designed plan. We would prefer to work on the most difficult wizard page. Make the code that is running in the background more robust rather than concentrating more on the user studies.
* @kruegers: More better solution is testing a subset. Just having the UI some other way. Doing some random test without actual implementation.
* @lisa: The intermediate study will not be an actual study. Analyze of the users how they understand the UI.
* @lisa: The implementation of the subgroups should be going in 2 different directions: Coding,UI design. The UI can be tested without the hard code. Models  for the back end. Similar UI design in the front end.
* Current plan: @rajiv
   * Getting the answers and creating json file.
   * Link to XSL.
   * Creating a UI for clafer.
   * Creating a UI for XSL.
* @kruegers: Divide the tasks into smaller tasks. Pen an issue and assign it to your respective subgroup members.

### CP report
* Creation of Prototype(Reviewed by UI gROUP)
* Explanation about the design of the prototype.
* @ahmed: UML diagrams to understand the sequence of working.
     * Explanation about the Code Extraction.
* @kruegers: Mock integration of block cipher.
     * Implement the creation of own provider.
* @lisa: Do not overload the pages nor have pages with single questions.Based on the reviews of the user study 1 code can be changed. The goal of code analysis is a complex one.
* Reviews on the Design Document CP part: Huge Text fields in the prototypes are not good.
* Next week goals: Wizard complete by next week.
* @kruegers: Reviewing the diagrams is not necessary by the mentors.
* @lisa: Finalize the planning.Documentation related to the project should be kept in one single place. Milestones should be defined in one single file and compulsory access to the mentors.
* @kruegers: Try  to implement as many engine classes as possible.

### UI report
* @sushmitha: Two types of prototypes created.
* One will be created by @sushmitha the second prototype will be created by @anan.
* By the end of next week the prototypes will be implemented and the user study will be conducted.
* @Lisa: Asked for Schedule ,plan, number of users,materials.
  * Usage of a software which will be able to record video for a long time.
* @sushmitha: Can we give working prototypes for the user or implemented tool.
* @lisa: Better to give the tool to the user.
* @anan: Weekly milestone
  * Two different tools.
* Suggestion on user studies by @lisa
  * Do not compare the current UI to the designed UI.
* @Lisa : How easy was it?
   * How many prototypes will you test?
   * How long will be the task?
   * How long are you planning to to give him the task?
   * metric for measurement?
   * What is wrong with the current UI?
   * Couple of questions related to every wizard should be defined.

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
