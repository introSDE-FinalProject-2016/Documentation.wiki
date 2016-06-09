# **Local Database Services (LDS)**

It's based on **SOAP** web service technology.  
This service is responsible for the management of the database. It provides methods for CRUD operation on the entity and in addition some useful method.  

***

### Person
* **getPersonList()** --> List<Person>
* **getPerson(idPerson)** --> Person
* **createPerson(Person)** --> idPerson
* **updatePerson(idPerson, Person)** --> idPerson
* **deletePerson(idPerson)**
* **getHistoryHealth(idPerson)** --> List<Measure>

### Goal
* **getGoalList()** --> List<Goal>
* **getGoal(idPerson, measureName)** --> List<Goal>
* **createGoal(Goal)** --> idGoal
* **updateGoal(idPerson, Goal)** --> idGoal
* **deleteGoal(idPerson, idGoal)**

### Measure
* **getMeasure(idPerson, measureName)** --> List<Measure>
* **createMeasure(Measure)** --> idMeasure
* **updateMeasure(idPerson, Measure)** --> idMeasure
* **deleteMeasure(idPerson, idMeasure)**
* **getMeasureValue(idPerson, measureName, idMeasureDefinition)** --> integer

### MeasureDefinition
* **getMeasureDefintionNames()** --> List<MeasureDefinition>
