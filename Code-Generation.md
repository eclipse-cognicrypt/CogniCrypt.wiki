This tutorial page describes how one would use CogniCrypt's code-generation feature. For a more technical description of how the code generation works in the background, please refer to [http://bodden.de/pubs/knr+17cognicrypt.pdf](Tool Paper on CogniCrypt) published at ASE 2017.

# Launching the Code Generator

CogniCrypt's code generator can most easily be triggered by clicking the CogniCrypt button in the Eclipse tool bar. In this case, CogniCrypt applies a number of heuristics to determine which project the code should be generated into. First and foremost, if a Java file is opened in the editor when the button is being clicked, CogniCrypt selects its project for code generation. Another way of triggering the code generator is through opening the context menu on the respective project and select the entry "Launch CogniCrypt" as displayed in the screenshot below.
[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/02Context.png|alt=CogniCrypt Context Menu]]

# Selecting a Task

When CogniCrypt launches, the following window pops up:

[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/03MainMenu.png|alt=CogniCrypt Main Menu]]

Here, the user first has to select in the upper dropdown menu which project it wants CogniCrypt to generate the code into. The dropdown menu is populated with all Java projects in the workspace. If CogniCrypt was launched by means of the context menu, it auto-selects the respective project. Otherwise, CogniCrypt runs the heuristics sketched above.

The second dropdown menu allows the user to select a cryptographic programming task. Currently, six tasks are supported. Once the user has selected both a project and a task they can continue.

# Configuring a Solution
For each task, CogniCrypt asks the user a number of questions. These questions help CogniCrypt configure the solution it provides the user with in the end. For the task ''Encrypt Data Using a Secret Key''(hereafter referred to as Encryption Task), CogniCrypt needs the user to answer the questions shown in the following screenshot:

[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/04Questions.png|alt=Questions for Encryption Task]]

The first question relates to the required security level as stronger security often impedes the performance of a given solution. Question 2 allows for an easier key generation by giving the user of the generated solution the opportunity to provide a password from which the key is derived. If 'no' is selected CogniCrypt generates code that employs the regular key generation mechanism of the JCA. The final question allows CogniCrypt's user to specify an input type for the encryption. The default data type are byte arrays. Should the user pick any other type, the generated code takes care of the type conversion for the user.

When the user has answered all questions, CogniCrypt configures a number of solutions for them and details them as in the screenshot below. These solutions are ordered by security in descending order, but they are all secure and also fulfil the constraints the user has specified through their answers on the previous page(s). Thus, the user may pick any of the proposed solutions by selecting it in the dropdown menu. Given CogniCrypt's target audience, it seems likely users will go for the auto-selected solution in most cases. Consequently, CogniCrypt auto-selects the most secure one by default. When the user has chosen a solution they can hit ''Finish'', which prompts CogniCrypt to generate the solution under the chosen configuration into the user's project.

[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/05ConfigurationSelection.png|alt=Final Screen for Solution Selection]]

# Integrating the Solution into the Application

For the each task, CogniCrypt generates two code artefacts. First, there is the actual implementation. It is always generated into a package called ''Crypto''. The encryption task is rather simple and merely comprises of one class as shown below. Other tasks might be more compley and require more code, though.
[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/07Encryption.png|alt=Actual Implementation of Encryption Task]]

The second artefact is a glue-code method called ''templateUsage'' showcasing to the developer how to properly use the implementation in their application. If, at the time of launching CogniCrypt, there is a Java file open in the Eclipse Editor that also belongs to the project the user selects on CogniCrypt's first screen, CogniCrypt generates the method into  this class assuming that it is the right context for it. Is either of those two conditions not met, i.e., either no Java is opened or the file's project does not match the selected project, CogniCrypt generates the method into a class Output, also under the ''Crypto'' package. 
[[https://github.com/CROSSINGTUD/CogniCrypt/blob/master/documentation/Images%20for%20Tutorial/06TemplateUsage.png|alt=Sample Method showcasing usage of Wrapper Code]]

Finally, to integrate the generated code into their application, the user may choose to simply call the ''templateUsage'' method or copy-paste the statements from the method they need in their code to the right place. By means of its [[code analysis|Code-Analysis]], CogniCrypt will ensure its user does not break the security during integration.