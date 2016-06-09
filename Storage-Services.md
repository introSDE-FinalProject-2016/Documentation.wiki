# **Storage Services (SS)**

It's based on **RESTful** web service technology.  
This service redirects the requests for the data sources from the upper level to the correct web service. CRUD operation on the entities redirected to the [Local Database Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Local-Database-Services) module. Finally, the [Adapter Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Adapter-Services) for getting picture and motivation quote. 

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