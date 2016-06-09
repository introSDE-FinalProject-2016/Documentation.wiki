# **Business Logic Services (BLS)**

It's based on **RESTful** web service technology.  
This module performs manipulation of the data and decisions. It receives requests from [User Interface](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Telegram-Bot) and from the [Process Centric Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Process-Centric-Services) and gets the data from the [Storage Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Storage-Services) to send results back.

***

### Person
* **readPersonListDetails()**
* **readPersonDetails(idPerson)**
* **insertNewPerson(Person)**
* **updatePerson(idPerson, Person)**
* **deletePerson(idPerson)**
* **readCurrentHealthDetails(idPerson)**
* **readHistoryHealthDetails(idPerson)**

### Goal
* **readGoalListDetails(idPerson)**
* **insertNewGoal(idPerson, Goal)**
* **readMotivationGoal(idPerson, measureName)**

### Measure
* **readMeasureDetails(idPerson, measureName)**
* **insertNewMeasure(idPerson, Measure)**
* **comparisonValueOfMeasure(idPerson, measureName)**
* **readMotivationHealth(idPerson, measureName)**



### MeasureDefinition
* **readMeasureDefintion()**


### II° Integration Logic: verifyGoal(idPerson, measureName)
* **readPersonDetails(idPerson)** --> BLS
* **updateGoal(idPerson, idGoal, inputGoalJSON)** --> SS
* **getPerson(idPerson)** --> SS
* **getMotivationGoal(idPerson, measureName)** --> BLS
* **getMeasureTypes()** --> SS
* **getPicture()** --> SS