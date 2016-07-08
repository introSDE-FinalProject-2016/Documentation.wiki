# **Storage Services (SS)**

It's based on **RESTful** web service technology.  
This service redirects the requests for the data sources from the upper level to the correct web service. CRUD operation on the entities redirected to the [Local Database Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Local-Database-Services) module. Finally, the [Adapter Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Adapter-Services) module for getting picture and motivation quote. 

***

### Person
* **getPersonList()** --> List<Person>
* **getPerson(idPerson)** --> Person
* **createPerson(Person)** --> idPerson
* **updatePerson(idPerson, Person)** --> idPerson
* **deletePerson(idPerson)**
* **getHistoryHealth(idPerson)** --> List<Measure>
* **getCount()** --> integer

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

### MeasureDefinition
* **getMeasureDefintion()** --> List<MeasureDefinition>

### External APIs
* **getQuote()**
* **getPictureGood()**
* **getPictureBad()**