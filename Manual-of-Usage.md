At the opening, the application shows the interface as represented in the Fig. 1.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/StartingInterface.JPG)
*Fig. 1: The picture represents the interface that will appear to the user at the opening
of the application*

A user can register on the network by pressing the 'Registration' button, filling in the registration form with their information and finally clicking the Submit button, as shown in Fig. 2. The user can also close the registration form by clicking the cross on the top right or reset all the fields with the Reset button.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/Registration.PNG)
*Fig. 2: The picture shows the registration form that appears to the user after pressing the Register button*


The user can access to its private informations by inserting its credentials (username and password) and clicking on the 'Login' button.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/Login.PNG)
*Fig. 3: The picture represents an example of login, using the credentials of the Ecord agency*


After a successfull login, the text fields and buttons become active and within the 'NetworkProjects' and 'MessagesReceived' tables the user can see its information. In particular, the first table shows the various data related to the projects in the network: the total budget, required to start the project; the progress, which represents the percentage of the funding received over the total budget; the name of the project; the project owner and the stake invested in that project by the company that logged in. 
The second table shows all the messages received by the agency that logged in. (Fig. 4)

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/AfterLogin.PNG)
*Fig. 4: The picture represents an example of how the interface will appear after a successfull login*

 
If the user wants to insert a new project in the network, it must specify the description, the project name and the total budget, and then click the 'Insert' button as shown in the Fig. 5.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/BeforeInserting.PNG)
*Fig. 5: The picture represents an example of insertion of a new project*


After the insertion of a new project, it will appear in the NetworkProjects table as shown in the figure Fig. 6.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/AfterInsertion.PNG)
*Fig. 6: The picture represents how the interface will appear after inserting a new project*


When the user wants to delete one of its project, it has to click on the corresponding row of the 'NetworkProjects' table and then the 'Delete' button as in the figure below. If the user tries to delete a project of which he is not the owner, but for which he had made a financing, the click of the 'Delete' button will only cause the reset of its stake for it. If the user wants to delete a project that is not its own and for which it has not made any financing, an alert window will be displayed.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/DeleteProject.PNG)
*Fig. 7: The picture represents how the interface will appear before deleting a project*


If the user wants to update its stake for a project, it has to click on the corresponding row of the table, inserts the new stake, and then clicks the 'Update' button, as in Fig. 8.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/UpdateStake.PNG)
*Fig. 8: The picture represents how the interface will appear before updating a stake*


For both messages and projects, by clicking on the corresponding row in the table the description will appear in their corresponding 'Description' text field .
As shown in the Fig. 9 and in the Fig. 10.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/DescriptionMessage.PNG)
*Fig. 9: The picture represents how the interface will appear after clicking on a row of the Messages Received table*

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/DescriptionProject.PNG)
*Fig. 10: The picture represents how the interface will appear after clicking on a row of the NetworkProjects table*


Finally, a user can accept or reject a message received from another company and send a new one. 
By selecting the row of the table 'MessagesReceived' and pressing the button 'Accept', the user agrees to make a new financing equal to the value of the stake expressed in the message. The images below show the application interface before and after pressing the 'Accept' button.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/BeforeAccepting.PNG)
*Fig. 11: The picture represents how the interface will appear before accepting a received message*



!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/AfterAccepting.PNG)
*Fig. 12: The picture represents how the interface will appear after accepting a received message*


The user can decide to refuse a received message by selecting the corresponding row of the table and pressing the 'Refuse' button.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/DeleteMessage.PNG)
*Fig. 13: The picture represents how the interface will appear before deleting a received message*

The user can send a new message to a company by entering a text, a stake and the id of the project to which the message refers, in their corresponding fields, and selecting the company receiving the message, Fig. 14.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/SendMessage.PNG)
*Fig. 14: The picture represents how the interface will appear before sending a new message*

Finally, only for simulative purpose, we've added two buttons, one for keyValue connection and one for mysql connection( through jpa). Setting one of them to red will cause the relative connection to go down, setting to green the viceversa.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/switchButtons.PNG)
*Fig. 15: The picture represents how the switch buttons will appear*