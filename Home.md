# Birthday-NameDay-JavaFX




## General description

 - GUI application that allows you to store a person with his date of birth, and automatically assignment date of Name-Day.
 - The Czech calendar is used in the application. To change it, it is necessary to overwrite the csv file _(Birthday_NameDay\All_Name_Day.csv)_. The write format must be preserved _(Name;dd.mm.yyyy)_.
 - Persons are stored in .xml file and Name-Day dates in .csv file.
 - You must [add](https://www.jetbrains.com/help/idea/javafx.html#add-javafx-lib) the JavaFX library﻿ to run the application in your IDE. 




## Detailed description

###  * Add Person 

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/add.PNG)

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/add2.PNG)

If the first name is in the Czech calendar, date of Name-day is assigned _(30.11)_

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/add3.PNG)




###  * Edit Person

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/Edit.PNG)

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/Edit2.PNG)

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/Edit3.PNG)




###  * Delete Person

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/del.PNG)

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/del2.PNG)

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/del3.PNG)




### * Add/Edit Name Day _(if the first name isn't in the Czech calendar)_

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/NDnon.PNG)

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/NDnon2.PNG)

The Name-Day date is assigned to all persons with a same name.

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/NDnon3.PNG)

The name is also added to the calendar _(Birthday_NameDay\All_Name_Day.csv)_

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/NDnon3-1.PNG)




### * Add/Edit Name Day _(if the first name is in the Czech calendar)_

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/NDinc.PNG)

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/NDinc2.PNG)

If the name is already in the calendar, it is not affected by the editing. Name Day date is saved to person collection.__(Birthday_NameDay\personCollection.xml)

![](https://github.com/hacekk/Birthday-NameDay-JavaFX/blob/main/screen/NDinc3.PNG)

