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

<h3>Components and Code Types</h3>
As we are all Android users, we will be using the Android platform to create our applications as it will be easier to test and manage. 

Because of this, we will be using Java to create our front-end and Java combined with C++ for the back-end.

We will be needing a database to store and sync data between multiple devices. Firebase is what we have chosen to use to store our data. We will also be using Java to connect to this database read and write from it. 

<h2>Mockups</h2>
[[https://raw.githubusercontent.com/FlatLife/FlatLife/master/Mockups/m1.png|alt=octocat]]
[[https://raw.githubusercontent.com/FlatLife/FlatLife/master/Mockups/m2.png|alt=octocat]]
[[https://raw.githubusercontent.com/FlatLife/FlatLife/master/Mockups/m3.png|alt=octocat]]
[[https://raw.githubusercontent.com/FlatLife/FlatLife/master/Mockups/m4.png|alt=octocat]]
[[https://raw.githubusercontent.com/FlatLife/FlatLife/master/Mockups/m5.png|alt=octocat]]

<h2>Build Process</h2>
We will split into two teams between our group. One-half working on creating the database and the other focusing on the core code of the application. 

<h4>Team 1 - Database Functionality</h4>
Shaye McKay

Gavin Trebilcock

<h4>Team 2 - Core Application Functionality</h4>
Josh Lieshout

Max Newall

After we having a structure completed for our application, members from each pair will split off into creating the interface and other aspects of the application as when ready. This will help us focus on the core workings of the application before making it look nice and attractive. This will also help delegate the load of work and ensure that we do not focus all our efforts on singular parts of the application. This will also help improve our quality of code as we will not be conflicting with each other's styles and will allow us to concentrate on the workings of our portion without having to have in-depth knowledge of the whole project. 

We have already set a time on Friday at 1:00 pm to meet every week to catch up on our progress of the project. We also have a group chat on Facebook that we can use to discuss the project and talk about any queries. We will aim to meet more a week and will arrange that through the Facebook chat. We will work from home mainly making sure we comment well with our changes to GitHub to show what we have changed. Also keeping in contact through Facebook will allow us to keep up to date with the rest of the team.

To ensure the quality of our project we will be using Travis CI to automatically build using Gradle and test the coverage using Coveralls. All these tools support Android projects.

<h2>Deadlines</h2>

1st May - Have Chores Checklist implemented and working with the database over multiple devices.

15th May - Basic interface design created and another feature implemented.

22nd May - Have all features implemented (4 main devices) and begin ironing out bugs

29th May - Have core functionality working and be able to test features on our own devices.

<h2>Functionality</h2>
<h3>Overview</h3>
Because each flat 'profile' will have more than a single member connected, we are going to create a remote database for users to sync their data with other users. These users will need to be connected to the internet to be able to make changes and see latest updates. They will still be able to read the latest updated changes synced to their device if they are offline.

When users make changes they will modify their local devices database and then sync that with the remote database. If another used in the same flat 'profile' and connected to the internet they will receive these changes as soon as the application can update.

<h3>Ownership of Profiles</h3>
The original user that creates the flat 'profile' will be set as the owner. The owner is allowed to add and remove people to the flat. They are also allowed to give other users of the flat 'profile' permissions to add users as well. If a flat 'profile' has no members left then it will be deleted. The flat owner has the option to remove all users and delete the flat 'profile' simultaneously. If the owner of the flat wants to leave the 'profile' they can do so by first giving another member of that profile their ownership rights and then can leave.

<h3>Firebase</h3>
Firebase is our method of choice for the remote database. As Firebase is a google product we will use their sign-in methods to add users to flat 'profiles' via sign in methods such as Google, Facebook, Twitter, etc. Those users will then be connected with their chosen flat profile. 

<h3>Billing Manager</h3>
With this feature, you will be able to set dates when bills will be due each month. You can input the total amount of a bill and decide whether you want to manually split it up between members or if you want it to automatically split it evenly between all members of the flat. You will be able to set up multiple bill payments simultaneously and set amounts for each member according to that bill. Members can then tick off what bills they have paid when they have paid them. This will allow each member a place to come and see what bills are due for them and show who is paying them on time and who is not.

<h3>Chores Checklist/Household Activities</h3>

These will work both in a similar way. Being able to set and activity or a chore on the interface and set reminders for such will be the main functionality of this feature. 

For Chores Checklist you will be able to create chores and assign members of your flat to them for certain days of the week. You can (or the user assigned) choose to set a reminder for that user to received a notification on their device to remind them that they chore needs to be done. When the user has (or has not) done their chores they can tick off that they have done it for that day. This will allow other members of the flat to see who is assigned to what chores on what days and who is completing them. 

The Household Activities will work much the same. Members will be able to create an activity for a certain date and time and have other members of the household receive a notification when the activity is created and also shortly before the activity begins. This will allow members to know about activities that the household will participate in.

<h3>Household Noticeboard</h3>
This will be a generally used feature for whatever the users desire. It will be basically a noticeboard where people can put statements, comments, announcements and more. Allowing members of the flat to communicate together.

<h2>Reasons for our Application</h2>
Most of our team are now in a flatting situation where we have multiple people living in the same household. We all agree that at times it can be hard to manage bill payments, and delegation of chores and getting things across to the other members of your household. We want to create an application that would help students like us or others in a similar type of living situation. With our main list of features, we hope to be able to make it easier to manage the problems mentioned before. Making it simple and easy to use will be key aspects that we will have to focus on to achieve this. Making life less stressful, not more frustrating is our main goal. 

<h2>Backup Plan</h2>
We have our main feature list and then our extras. We will do our best with our deadlines to include as many features as possible, but if time runs out on us we can cut out the features that will not be core aspects of our application.

We understand it is difficult to build an application with networking and remote database features. We feel that this is a core part of our application and will do our best to achieve this. However, if we do not manage to successfully achieve this then we will resort our application to being locally based. Being an application that still has the included features but will be only local to the user running it. If a user wants to share data with another they will have to do that personally. We feel this will still be a great application if we have to resort to this option.