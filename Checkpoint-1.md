Team Members: Hamza Shaikh, Sofia Kardonik, Lily Chieng, Nicole Dahl, Ahad Karedia, Matthew Vu, Nicholas Chan

Dr. Abhay Samant

TA: Santhosh Saravanan

EE461L Software Lab

12, February 2022 

**Checkpoint 1**

**R1-1: Project Plan**

Sprint Velocity



* Project Duration: Feb 12 - April 25 (10 weeks)
* Meet up once a week, host a “scrum” and tell everyone what you did the past week and what you plan on doing for the following week
* Split front end and back end into two separate “repositories” 

<table>
  <tr>
   <td>
Sprint / Velocity
   </td>
   <td>Time
   </td>
   <td>Team
   </td>
   <td>Focus
   </td>
  </tr>
  <tr>
   <td>Sprint 1 
<p>
~10% of tasks
   </td>
   <td>Week 1
   </td>
   <td>All members
   </td>
   <td>Setup website hosting
   </td>
  </tr>
  <tr>
   <td>Sprint 2
<p>
~30% of tasks
   </td>
   <td>Week 2-4
   </td>
   <td>All members
   </td>
   <td>Front end Development (GUI)
<ul>

<li>Sign In Area + Data Encryption

<li>Creating projects

<li>CSS/HTML styling
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>Sprint 3
<p>
~50%
   </td>
   <td>Week 5-9
   </td>
   <td>All members
   </td>
   <td>Back end Development (Server, DB)
<ul>

<li>Data management (OOP)

<li>Cloud DB 

<li>API, accessing DB
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>Sprint 4
<p>
~10%
   </td>
   <td>10
   </td>
   <td>All members
   </td>
   <td>Finishing touches on connecting GUI and server
   </td>
  </tr>
</table>


Collaboration Tools



* Google drive 
* [Github](https://github.com/lilychieng/EE461L-SP22-Lab-Group)
* GroupMe
* Zoom 

Implementation Methodology



* React js / bootstrap
* Python (OOP)
* MongoDB
* Heruko cloud deploy or AWS 

**R1-2: All Features and Initial Work Items for Features**

TODO: Maybe change user story content since they do not necessarily have to have a 1-1 correspondence with user stories.

Features

_User Management_



* Sign-in area
    * “As someone using the app frequently, I want a simple, user-friendly GUI that allows me to easily login and logout with my information being stored.”
* New project creation
    * “As a user, I want to easily be able to start new projects that I can save on the database. I should be able to customize my project during creation, but there should not be so many features that it is a confusing process.”
* Area to log in to existing projects
    * “I want to be able to save progress on my project at any point and continue from my save point.”
* User information and project information database
    * “When accessing existing projects I should be able to search for projects by keywords or title. I should also have the option to sort projects by typical filters like alphabetical order or date of creation”
    * Research: how to use MongoDB for our database when creating/accessing private user project information and login credentials.
* API to access database information
    * “As one of many users, I want to be able to sign in using various devices and obtain up-to-date information from the website.”
* Security features to encrypt password and user ID information
    * “As a user, I want to know that my information is protected such as my password. The backend of the program or malicious third-parties should not be able to access my account.” 
    * Research: Encryption and decryption

_Resource Management_



* Display area for capacity and availability of hardware sets
    * “I need to see which hardware sets are available to know which ones to check out. It should not be possible to checkout a HW set that is not available.” 
    * Research: Sorting methods for the required hardware sets
* Database to store and retrieve HW information
* Display area that shows number of units of hardware sets the user wants to checkout and later check-in

_Data Management_



* Display area for the public datasets available for download
    * “As a user, I want to know the format of the data that I am downloading beforehand. This allows me to easily develop a parsing program for the needs of my project.”
    * Research: Is it correct to hardcode metadata for each dataset?  
* An option to download each dataset as a .zip file
    * “As a user, I want the dataset in a compressed format so that it won’t take a lot of time to download. I would also want it in a format that I could easily decompress when need be. This would allow me to easily share the dataset with others with the knowledge that they can open it themselves.”
    * Research: Exporting .zip files

**R1-3: High Level Sketch**

Data flow sketch: API calls, database to application, application to end user

![](https://i.ibb.co/tHtnnX4/Blank-diagram.png)




* Username/Password
* Resource Management, Data Management 
* 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/hKFPP8N/gui4.png" alt="gui4" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/BL5KtM0/gui3.png" alt="gui3" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/k8tZJmN/gui2.png" alt="gui2" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/KLGhnd9/gui1.png" alt="gui1" border="0"></a>
<a href="https://ibb.co/dfqXXgr"><img src="https://i.ibb.co/K5kBBwX/Blank-diagram.png" alt="Blank-diagram" border="0"></a>



**R1-4: Tools and Approach** 

Tools



* Python: Creating objects to hold users and hardware sets
    * PyTest: Unit testing a modular approach to programming
    * Django: Back-end web framework
* React.js: UI/UX construction (built on CSS, HTML, JS)
* Heruko: Cloud hosting for remote application deployment
* MongoDB: Database storage for items like usernames, passwords, projects, settings, etc.

Approach



* Build simple website at first as POC
* Build a stage for our GUI to place smaller components
* Build system with minimum requirements first and add on additional features later
* Regularly meet to discuss progress and the next steps in the website development process