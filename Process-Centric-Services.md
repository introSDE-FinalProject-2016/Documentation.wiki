# **Process Centric Services (PCS)**

It's based on **RESTful** web service technology.
This web service implements two integration logics, which call 5 services sequentially from the [Business Logic Services]() and [Storage Services]() modules. It acts as a service orchestration.  

***

### I° Integration Logic: comparisonValue(idPerson, measureName)
* **readPersonDetails(idPerson)** --> BLS
* **comparisonValueOfMeasure(idPerson, measureName)** --> BLS
* **readMeasureTypes()** --> SS
* **getQuote()** --> SS


### II° Integration Logic: verifyGoal(idPerson, measureName)
* **readPersonDetails(idPerson)** --> BLS
* **updateGoal(idPerson, idGoal, inputGoalJSON)** --> SS
* **getPerson(idPerson)** --> SS
* **getMotivationGoal(idPerson, measureName)** --> BLS
* **getMeasureTypes()** --> SS
* **getPicture()** --> SS