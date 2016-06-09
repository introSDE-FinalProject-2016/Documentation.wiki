# **Process Centric Services (PCS)**

It's based on **RESTful** web service technology.  
This service receives requests from the [User Interface](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Telegram-Bot) and redirects them to [Business Logic Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Business-Logic-Services) or to [Storage Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Storage-Services) modules. This web service implements two integration logics, which call various methods sequentially from the BLS and SS. It acts as a service orchestration.  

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