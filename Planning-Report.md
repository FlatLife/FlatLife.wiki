<h1>Flat Life Application</h1> 
<h1>Planning Report</h1>

<h2>What we want to achieve</h2>
We want to create an application for students or others who live in communal living environments. With this application we aim to make it easier and less stressful for people to manage responsibilities such as bills, chores, eating arrangements etc. Having other added features such as a public noticeboard and arranged activities for members of a household to all have access too will give benefits to everyone.

<h2>Feature List</h2>

- Billing Manager  
- Chore Checklist  
- Household Activities  
- Household Noticeboard  
<h4>Sub-Feature List</h4>

- TBC

<h3>Components and Code Types</h3>
As we are all android users, we will be using the android platform to create our applications as it will be easier to test and manage. 

Because of this we will be using Java to create our front end and C++ for the backend.

We will be needing a database to store and sync data between multiple devices. Firebase is what we have chosen to use to store our data. We will also be using Java to connect to this database read and write from it. 

<h2>Build Process</h2>
We will split into two teams between our group. One half working on creating the database and the other focusing on the core code of the application. 

<h4>Team 1 - Database Functionality</h4>
Shaye McKay

Gavin Trebilcock

<h4>Team 2 - Core Application Functionality</h4>
Josh Lieshout

Max Newll

After we having a structure completed for our application, members from each pair will split off into creating the interface and other aspects of the application as when ready. This will help us focus on the core workings of the application before making it look nice and attractive. This will also help delegate the load of work and ensure that we do not focus all our efforts on singular parts of the application. This will also help improve our quality of code as we will not be conflicting with each others styles and will allow us to concentrate on the workings of our portion without having to have in-depth knowledge of the whole project. 

<h2>Functionality</h2>
<h3>Overview</h3>
Because each flat 'profile' will have more than a single member connected, we are going to create a remote database for users to sync their data with other users. These users will need to be connected to the internet to be able to make changes and see latest updates. They will still be able to read the latest updated changes synced to their device if they are offline.

When users make changes they will modify their local devices database and then sync that with the remote database. If another used in the same flat 'profile' and connected to the internet they will receive these changes as soon as the application can update.

<h3>Ownership of Profiles</h3>
The original user that creates the flat 'profile' will be set as the owner. The owner is allowed to add and remove people. They are also allowed to give other users of the flat 'profile' permissions to add users as well. If a flat 'profile' has no members left then it will be deleted. The flat owner has the option to remove all users and delete the flat 'profile' simultaneously. If the owner of the flat wants to leave the 'profile' they can do so by first giving another member of that profile their ownership rights and then can leave.

<h3>Firebase</h3>
Firebase is our method of choice for the remote database. As Firebase is a google product we will use their sign in methods to add users to flat 'profiles' (sign in methods such as, Google, Facebook, Twitter, etc). Those users will then be connected with their chosen flat profile. 

<h3>Billing Manager</h3>

<h3>Chores Checklist/Household Activities</h3>
These will work both in a similar way

<h3>Household Noticeboard</h3>

<h2>Reasons for our Application</h2>
Most of our team are now in a flatting situation where we have multiple people living in the same household. We all agree that at times it can be hard to manage bill payments, delegation of chores and getting things across to the other members of your household. We want to create an application that would help students like us or others in a similar type of living situation. With our main list of features we hope to be able to make it easier to manage the problems mentioned before. Making it simple and easy to use will be key aspects that we will have to focus on to achieve this. Making life less stressful, not more frustrating is our main goal. 
