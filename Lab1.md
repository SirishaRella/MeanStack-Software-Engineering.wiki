# Mashup Web Application
__________________________________________________________________________________________________________________________
# Submitted By:
* ### Team Member - 1 
* ### Name: Sirisha Rella
* ### Class-ID: 43
* ### Team Member - 2 
* ###  Name: Rajeshwari Cholleti
* ###  Class-ID: 08
__________________________________________________________________________________________________________________________

# **Objective:**
Developing a application with the following features:
* OAuth Login Page
* Registration and Login Pages.
* Local Storage to store the user data.
* ProfileInfo Page that displays data pulled from localstorage.
* Homepage that contains a mashup service which comprises one Knowledge service.
* About page which says Project Information.
* Contact Page comprises of Contact Information
* Used CSS, Bootstrap, CSS Icon library, Jquery, AngularJS for better UI and Behavior.
* Jslint for Checking JS errors.
* Class diagram for school library system
* Zenhub Milestones.
_________________________________________________________________________________________________________________________
# **1.Login and Registration:**

**Step:1**

Created google client_id for using google API.

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/ClientId_Credentials.PNG)

**Step:2**

Google Sign in button. g-signin2 is a google class that provides us google button for logging in. It calls onSignIn() method on successful login.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/googleSigninHtml.PNG)

**Step:3**

Google Signin() and Signout() functions of API.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/OAuthSignin%26Signout.PNG)

# **2.Registration and Login Page**

GUI of application
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/Registration%26LoginPage.PNG)

# **3.Localstorage:**

localstorage for storing details and authorizing user for login.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/localstorageRegDetails.PNG)

# **4.Profile Info:**

Displays profile info for the user logged in. Retrieves details from the local storage.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/Profile%20Info%20Page.PNG)

# **5.Mashup Service:**

We have used Knowledge graph search API that pulls the information based on the user's input and text to speech API is used to convert the description text to Speech API.

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/HomePage.PNG)

API calls from angularJS functions.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/APICallsScreenshots.PNG)


# **6. About Page**
Displays information about project details.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/About%20Page.PNG)

# **7.Contact Page:**

Displays Contact Information. Used bootstrap flip card to show the contact details. User on hover of the image, it flips to the other side to display contact details.

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/flipcardsScript.PNG)

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/ContactInfo_Page.PNG)

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/ContactInfoPage_2.png)

# **8. JSLint:**

Used Jslint to identify JS compile errors and modified accordingly.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/Jslint.PNG)

# **9. Class Diagram:**
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/Class%20Diagram.png)

# **Zenhub:**

**Zenhub board that shows all issues.**
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/Zenhub%20Board.png)

**Login and Registration pages milestone.**
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/MileStone_1.png)

**OAuth Login Page milestone**
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/MileStone_2.png)

**Mashup Page Milestone**
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab1/Documentation/MileStone_3.png)

# Video URL:
https://youtu.be/CsTaKtdZmrY

# **References:**
* https://www.w3schools.com/
* https://developers.google.com
* https://www.ibm.com/watson/services/text-to-speech
* https://facebook.com

# Contribution By:
### Sirisha Rella - 43
* Oauth Login
* Login and Registration Pages.
* Local Storage.
* Profile Page to display local storage details.
* JSLint Check
* Github Wiki

### Rajeshwari Cholleti - 08
* Knowledge Graph Search API
* Text to Speech API
* Home Page for working project 
* About Page - Description of the project
* Contact Page - Contact information
* Class Diagram 
* Zenhub