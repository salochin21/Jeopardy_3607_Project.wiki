# Design patterns and SOLID principles 

There were several design patterns used in this project: 

* **Observer**-
Classes involved:
Observer, Logger, FileObserver

This design was used to track all interactions with the application. 

* **Composite**- 
Classes involved:
QuestionComponent, Question, QuestionBank

The design was used to contain all Categories as well as all questions.
The design was used to contain all Categories in QuestionBank(Stored as ArrayList) which contain multiple questions while allows both classes o have similar behaviour(displayQuestion()).

* **Command**-
Classes involved:
Command interface, RemoteControl ,QuestionPicker, AnswerPicker

This design pattern is used to allow players to select Questions and Answers. It was selected to implement different Commands without being tightly coupled to Remote Control.

## SOLID principles  

* **Single Responsibility**-Class Player only provides the details for a Player state such as Name , ID and score with accessors.

* **Open/Closed**-Command interface: Allow for more Commands to be added without changing RemoteControl.

* **Liskov Substitution**- 
All displayQuestions (QuestionBank, Question) implementations can be substituted for each other in QuestionComponent interface 

* **Interface Segregation**- Interfaces Command and Observer are small interfaces that allow

* **Dependency Inversion**- 
RemoteControl invokes Commands (QuestionPicker, AnswerPicker) from the interface Command interface instead of using concrete commands.

