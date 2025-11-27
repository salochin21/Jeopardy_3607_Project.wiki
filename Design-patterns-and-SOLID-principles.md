# Design patterns and SOLID principles 

There were several design patterns used in this project: 

* Observer-This design was used to track all interactions with the application. 

* Composite- The design was used to contain all Categories as well as all questions.

* Command-
Classes involved:
Command interface, RemoteControl ,QuestionPicker, AnswerPicker

This design pattern is used to allow players to select Questions and Answers. It was selected to implement different Commands without being tightly coupled to Remote Control.

## SOLID principles  

* Single Responsibility-Class Player only provides the details for a Player such as Name , ID and score with accessors.

* Open/Closed-  
Command interface: Allow for more Commands to be added without changing RemoteControl.

* Liskov Substitution- 
All displayQuestions (QuestionBank, Question) implementations can be substituted for each other in QuestionComponent interface 

* Interface Segregation- Interfaces Command and Observer 

* Dependency Inversion- 
RemoteControl invokes Commands (QuestionPicker, AnswerPicker) for the interface Command 

