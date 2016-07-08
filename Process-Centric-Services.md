# **Process Centric Services (PCS)**

It's based on **RESTful** web service technology.  
This service receives requests from the [User Interface](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Telegram-Bot) and redirects them to [Business Logic Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Business-Logic-Services) or to [Storage Services](https://github.com/introSDE-FinalProject-2016/Documentation/wiki/Storage-Services) modules. This web service implements two integration logics, which call various methods sequentially from the BLS and SS. It acts as a service orchestration.  

***

### I° Integration Logic: insertNewMeasure(idPerson, measureName, measureValue)
* **setMeasure(idPerson, measureName, value)** --> SS (save a new measure into DB)
* **checkGoal(idPerson, Measure)** --> BLS (check if the new measure satiesfies a goal)
* **getMotivationQuote()** --> BLS (return a motivation quote)
* **getCurrentHealth()** --> BLS (send list of current measures to the client)


### II° Integration Logic: countGoalsAchieved(idPerson) 
* **getListGoals(idPerson)** --> BLS (get list of goals)
* **getPictureForGoalAchieved()** --> SS (return picture associated if an achieved goal)
* **getPictureForGoalNotAchieved()** --> SS (return picture associated if an not achieved goal)
* **getGoalsListAchieved(idPerson)** --> BLS (send list of achieved goals to the client)