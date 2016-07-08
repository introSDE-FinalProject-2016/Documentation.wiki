# **Business Logic Services (BLS)**

It's based on **RESTful** web service technology.  
This service performs manipulation of the data and decisions. It receives requests from [User Interface](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Telegram-Bot) and from the [Process Centric Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Process-Centric-Services) modules and gets the data from the [Storage Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Storage-Services) module to send results back.

***

### Person
* **readPersonListDetails()** --> List<Person>
* **readPersonDetails(idPerson)** --> Person
* **insertNewPerson(Person)** --> idPerson
* **updatePerson(idPerson, Person)** --> idPerson
* **deletePerson(idPerson)** 
* **readCurrentHealthDetails(idPerson)** --> List<Measure>
* **readHistoryHealthDetails(idPerson)** --> List<Measure>

### Goal
* **readGoalListDetails(idPerson)** --> List<Goal>
* **insertNewGoal(idPerson, Goal)** --> idGoal
* **readGoalByMeasureName(idPerson, measureName)** --> List<Goal>
* **readMotivationGoal(idPerson, measureName)**

### Measure
* **readMeasureDetails(idPerson, measureName)** --> List<Measure>
* **insertNewMeasure(idPerson, Measure)** --> idMeasure
* **readMeasureByMeasureName(idPerson, measureName)** --> List<Measure>
* **readMotivationHealth(idPerson, measureName)**
* **checkMeasureWithGoal(idPerson, idMeasure)** --> Boolean

### MeasureDefinition
* **readMeasureDefintion()** --> List<MeasureDefinition>