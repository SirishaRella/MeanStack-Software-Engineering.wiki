* **Name:** Sirisha Rella
* **Class-no:** 43
__________________________________________________________________________________________________________________________
**# Objective:**
The purpose of this application is to display the item_name,calories and served weight in grams based on user input. The application also converts the text to speech of the input text using Watson text to speech API.
__________________________________________________________________________________________________________________________
**# Code Snippets:**

This is the view part of the application. It has two controllers. One is parent controller and the second one is child controller. The first controller has view part of form and table and the child controller  view has audio elements in it.
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP3/View.PNG)

Styling part of the application
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP3/Styling.PNG)

It has two functions. getCaoriesInfo() function is used for calling the nutritionix API and displays the result in the table. audioPlay() function is responsible for appending HTML content and play the audio.
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP3/Controllers.PNG)

__________________________________________________________________________________________________________________________
**# GUI Screenshots:**

**Step:1**

This is the home page of the application. It has a text box that accepts input from the user and button which on click calls the rest api to retrieve the item details.
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP3/GUI_1.PNG)

**Step:2**
It displays the information in a table and converts the input text to speech format.
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP3/GUI_2.PNG)

__________________________________________________________________________________________________________________________

**# References:**
* https://w3schools.com/angular/
* https://stackoverflow.com