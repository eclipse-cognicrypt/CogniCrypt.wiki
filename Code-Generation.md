# Launching the Code Generator

CogniCrypt's code generator can most easily be triggered by clicking the CogniCrypt button in the Eclipse tool bar. In this case, CogniCrypt applies a number of heuristics to determine which project the code should be generated into. First and foremost, if a Java file is opened in the editor when the button is being clicked, CogniCrypt selects its project for code generation. Another way of triggering the code generator is through opening the context menu on the respective project and select the entry "Launch CogniCrypt" as displayed in the screenshot below.
[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/02Context.png|alt=CogniCrypt Context Menu]]

# Selecting a Task

When CogniCrypt launches, the following window pops up:

[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/03MainMenu.png|alt=CogniCrypt Main Menu]]

Here, the user first has to select in the upper dropdown menu which project it wants CogniCrypt to generate the code into. The dropdown menu is populated with all Java projects in the workspace. If CogniCrypt was launched by means of the context menu, it auto-selects the respective project. Otherwise, CogniCrypt runs the heuristics sketched above.

The second dropdown menu allows the user to select a cryptographic programming task. Currently, six tasks are supported. Once the user has selected both a project and a task they can continue.

# Configuring a Solution
Todo Stefan: Continue here.

[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/04Questions.png|alt=Questions for Encryption Task]]
[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/05ConfigurationSelection.png|alt=Final Screen for Solution Selection]]


# Integrating the Solution into the Application

[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/06TemplateUsage.png|alt=Sample Method showcasing usage of Wrapper Code]]
[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/07Encryption.png|alt=Actual Implementation of Encryption Task]]