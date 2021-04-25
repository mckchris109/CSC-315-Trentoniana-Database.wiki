Welcome to the stage-2b-group-13 wiki!

Kyle Novoa, Matt Hannum, Alexis Kirk, Zach Mataya, Chris McKeever

Project Name: Trentoniana Library Database of Oral Histories

The Trenton Library of Oral Histories will be a database with the intention of storing a series of oral histories in a way that it will be easily accessible, secure, and efficient both in time complexity and data use storage

Documents:
In order to create a database that can be accessed efficiently, a file to sort the data will need to be created. this will improve efficiency and usability as a sorted algorithm will be more effective on time complexity for querying and updating data as well as requiring less time of the user, improving usability. 

The database itself will be another file we will have to create while working with this project. It will incorporate the oral histories provided by the library as files that can be accessed through a user interface.

In order to prevent malicious or false uploads to the database, a password will need to be inputted before an upload occurs. the password identification will be a separate file that will require implementation.

Project proposal can be found at:
docs/Project Proposal Group 13.pdf

Stage II
https://github.com/TCNJ-degoodj/stage-2b-group-13/blob/main/docs/Project%20Proposal%20Group%2013.pdf


Stage III:
https://github.com/TCNJ-degoodj/stage-2b-group-13/blob/main/docs/ER%20and%20Relational%20Schema.pdf

![ER Diagram and Relational Schema](https://github.com/TCNJ-degoodj/stage-2b-group-13/blob/main/docs/Database%20project%20315.jpeg)
ER Diagram and Relational Schema


Stage IV Design:
https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/docs/Stage%204%20CSC%20315%20Group%2013.pdf


![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/NormalizationPic.jpeg)
![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/Normalization1.png)
![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/Normalization2.png)

Transcript is dependent on Mp4_file which is dependent on Identifier so it does not meet the requirement of no transitive dependencies.  The other tables all elements are dependent on their primary key or are foreign keys.

Different Views

User:
1. Search for info using different searching methods
2. Propose changes to the database

Admin:
1. Can change the database by updating current info or add new entries
2. Can view user suggestions and approve or deny them

Transactions

User:
1. Search based on speaker
2. Search based on contents
3. Propose a change

Admin:
1. Add a new entry
2. Update an existing entry
3. Delete an entry
4. Approve or deny a change

![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/Queries1.png)
![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/Queries2.png)
![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/Queries3.png)
![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/Queries4.png)
![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/Queries5.png)
![](https://github.com/TCNJ-degoodj/stage-iv-group-13/blob/main/wiki-pictures/Queries6.png)

Images of the UI:
Home Screen
![](https://github.com/TCNJ-degoodj/stage-v-group-13/blob/main/Pictures/Home%20Screen.JPG)
Results When View All Entries Selected
![](https://github.com/TCNJ-degoodj/stage-v-group-13/blob/main/Pictures/Results.JPG)

If a user attempts to delete data from the database with an invalid or null entry, no changes are made and the page is refreshed.
If a user searches without specifying any information, all of the information will be given.
Updated on: 4/23/21