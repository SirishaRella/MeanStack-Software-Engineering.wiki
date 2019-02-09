# Submitted By:
* Name: Sirisha Rella
* Class-Id: 43
__________________________________________________________________________________________________________________________
# Objective:
The purpose this application is to develop a expressJS application with following features:
* To create a new collection and database in mlab account and add user.
* To create Documents and insert them in database.
* Perform search based on major and display the results.
_________________________________________________________________________________________________________________________
# Step-1:

Mlab Account:

Created Mlab account with database as icp9 and collections as studentdetails.
![](https://github.com/SirishaRella/MeanStack-Software-Engineering/blob/master/ICP9/Documentation/mlab.PNG)

# Step-2:

Pug file which is a templating engine in expressJS displays a form to register student details in mongodb.

![](https://github.com/SirishaRella/MeanStack-Software-Engineering/blob/master/ICP9/Documentation/pug_register.PNG)

Code Snippet in expressJS that loads the register page in localhost:3000/

![](https://github.com/SirishaRella/MeanStack-Software-Engineering/blob/master/ICP9/Documentation/express_first.PNG)

GUI that displays the pug file 
![](https://github.com/SirishaRella/MeanStack-Software-Engineering/blob/master/ICP9/Documentation/GUI-1.PNG)

# Step-3:

Onclick of submit button a post method is called that registers the details in mlab cloud mongodb database and displays a homepage that asks user input to search in database based on major.

ExpressJS code snippet that calls /student REST API that registers details in mongodbdatabase
![](https://github.com/SirishaRella/MeanStack-Software-Engineering/blob/master/ICP9/Documentation/express_post.PNG)

displays pug file on submission of the details.
![](https://github.com/SirishaRella/MeanStack-Software-Engineering/blob/master/ICP9/Documentation/dd_pug.PNG)

Search API for searching the details in the collection in Mongodb.
![](https://github.com/SirishaRella/MeanStack-Software-Engineering/blob/master/ICP9/Documentation/express_search.PNG)

Displays details based on search keyword.
![](https://github.com/SirishaRella/MeanStack-Software-Engineering/blob/master/ICP9/Documentation/GUI-2.PNG)

________________________________________________________________________________________________________________________

# References:
* https://www.tutorialspoint.com/expressjs/index.htm
* https://mlab.com