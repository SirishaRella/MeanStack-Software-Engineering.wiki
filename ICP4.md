# * **Name:** Sirisha Rella
# * **Class No:** 43
# * **Title:** Translate Android Application
__________________________________________________________________________________________________________________________
 **Objective:**
The purpose of this application is to translate the user to input to a selected language and displays on the interface of the screen.
__________________________________________________________________________________________________________________________
# * **GUI Screenshots:**

**Login Page:**

This is a login page where user will enter username and password to login to the application.
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP4/Login_GUI.PNG)

**Translation Text**

The user will enter the text that is to be translated and selects appropriate language from dropdown.
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP4/TranslateText_GUI.PNG)

**Conversion Text**

The convert button coverts the text to the relevant language that user is selected and displays on the application.

![](https://github.com/SirishaRella/MeanStack/blob/master/ICP4/Converted_Text.PNG)
__________________________________________________________________________________________________________________________

# * **Code Snippets Screenshots:**

**Step-1**

Snipper tag in xml file to add drop down in the android application.

![](https://github.com/SirishaRella/MeanStack/blob/master/ICP4/Spinner_code.PNG)

**Step-2:**

We add the list of items in strings.xml file that is to be displayed in the drop down.

![](https://github.com/SirishaRella/MeanStack/blob/master/ICP4/spinnerItems.PNG)

**Step-3:**
We are passing appropriate source text that user typed and then selected language item from drop down to API to get the converted text.

![](https://github.com/SirishaRella/MeanStack/blob/master/ICP4/TranslateAPI.PNG)


**Step-4:**

This method is called on clicking of the logout button and intent helps to navigate the page to a login page and displays a toast message saying the user logged out successfully.
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP4/logoutMethod.PNG)
__________________________________________________________________________________________________________________________

# * **Questions:**

* **Different types of Layouts:**
View is a parent class for all UI elements. ViewGroup is a base class for all layouts and containers. A layout defines the visual structure for user interface.

**Layout Diagram**
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP4/Layouts.PNG)

**Linear Layout:**
A linear layout aligns the elements in a single direction either horizontally or vertically. 

**Relative Layout:**
Relative layout aligns elements based on its parent or sibling.

**Frame Layout:**
Frame layout aligns elements on top of one another. It helps to create frames of our photos. 

**Constraint Layout:**
A constraint layout allows to align elements position and size in a flexible way. There are different types of constraints. They are:
1. Relative Positioning
2. Margins
3. Centering Positioning 
4. Circular Positioning
5. Visibility Behavior
6. Dimensions Constraints
7. Chains
8. Virtual Helper Objects
9. Optimizer.

* **Intent:**
Intent is a messaging object helps to navigate between activities of the component or in between components.

There are two types of intents:
1. Implicit intent
2. Explicit intent

**Implicit intent:**

Implicit intent does not name a specific activity/component. Instead, we give general action where it navigates to other component and does action accordingly.
For example:
Whenever we try to open any photo in our phone it shows a pop up a message saying with what app would you like to open and shows the options like windows photo viewer, Firefox etc. This does by app implicitly. 

**Explicit intent:**

In explicit intent we mention the activity/component name to which the page or component should navigate. 
Example:
Navigating from one page of android to another page. 

**Does android application have a main function?**
No, Android doesn't have any layouts. It mentions in AndroidManifest.xml file of which activity should start first. There is oncreate() method in activity file that is called then. Later part of navigation between activities will be taken by Intent. 
__________________________________________________________________________________________________________________________

# * **References:**
* https://www.youtube.com/watch?v=uoZyj298uhE&t=921s
* https://developer.android.com/