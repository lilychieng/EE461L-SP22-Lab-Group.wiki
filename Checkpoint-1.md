# R1-1: Project Plan

**Sprint Velocity**



* Project duration: Feb 12 - April 25 (10 weeks)
* Meet up once a week, host a “scrum” with individual team members reporting on progress from the previous week and planned work for the following week
* Split front end and back end into two separate “repositories”

<table>
  <tr>
   <td>
Overview
   </td>
   <td>Sprint / Velocity
   </td>
   <td>Team
   </td>
   <td>Focus
   </td>
  </tr>
  <tr>
   <td>Website Hosting / Setup
   </td>
   <td>Sprint 1 
<p>
~10% of tasks
   </td>
   <td>All Members
   </td>
   <td>Setup website hosting
   </td>
  </tr>
  <tr>
   <td>Front End Development (GUI)
   </td>
   <td>Sprint 2
<p>
~30% of tasks
   </td>
   <td>All Members
   </td>
   <td>Week 2:
<ul>

<li>Create pages and simple elements for: 
<ul>
 
<li>Sign-in area 
 
<li>Creating and working on existing projects
 
<li>Viewing HW sets
</li> 
</ul>

<li>Page navigation elements

<li>Very simple styling for layout purposes

<p>
Week 3:
<ul>

<li>Data Encryption/Decryption of login credentials (maybe this is back end??)

<li>Project creation customization elements

<p>
Week4: 
<ul>

<li>CSS/HTML styling / “prettify” website pages
</li>
</ul>
</li>
</ul>
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>Back End Development (Server)
   </td>
   <td>Sprint 3
<p>
~50%
   </td>
   <td>All Members
   </td>
   <td>Backend Development (Server, DB)
<p>
Week 5:
<ul>

<li>Data structures/management (OOP) 
<ul>
 
<li>Login credentials
 
<li>New and existing projects
 
<li>Hardware set info
</li> 
</ul>

<li>Setup Cloud DB

<p>
Week 6-8:
<ul>

<li>API, accessing DB 
<ul>
 
<li>Login/authentication 
 
<li>Loading existing projects
 
<li>HW sets
 
<li>Download datasets

<p>
Week 9:
<ul>

<li>Additional features 
<ul>
 
<li>Search bar and filters for projects
 
<li>Login encryption (if not done on the front end)
 
<li>Easy mobile interface
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
   </td>
  </tr>
  <tr>
   <td>Final Touches
   </td>
   <td>Sprint 4
<p>
~10%
   </td>
   <td>All Members
   </td>
   <td>Week 10: 
<ul>

<li>Finishing touches on connecting GUI and server
</li>
</ul>
   </td>
  </tr>
</table>


Collaboration Tools



* Google drive 
* [Github](https://github.com/lilychieng/EE461L-SP22-Lab-Group)
* [Jira](https://g3-461l-17690.atlassian.net/)
* GroupMe
* Zoom  


Implementation Methodology:



* Agile 


# R1-2: All Features and Initial Work Items for Features

Research: 



* Learn to use MongoDB and PyMongo to create and access private user project information and login credentials.
* Exporting MongoDB datasets as .zip files.
* Determine secure methods of encryption for private information as well as ways to decrypt this data.
* Proper OOP implementation for hardware sets as well as appropriate sorting methods for them
* Should metadata for datasets be hardcoded?
* Cloud deployment of the service to Heroku
* Module and back-end creation compatible with PyTest standards

Features / User Stories:

_User Management_



* Sign-in area.
    * “As someone using the app frequently, I want a simple, user-friendly GUI that allows me to easily log in and log out while keeping my login information secure.”
* New project creation.
    * “I want to easily be able to start new projects that I can save on the database. I should be able to customize my project during creation, but there should not be so many features that it is a confusing process.”
* Area to log in to existing projects.
    * “I want to be able to save progress on my project at any point and continue from my save point without any loss of prior work.”
* User information and project information database.
    * “When accessing existing projects I should be able to search for projects by keywords or title. I should also have the option to sort projects by typical filters like alphabetical order or date of creation.”
* API to access database information.
    * “As one of many users, I want to be able to sign in using various devices and obtain up-to-date and consistent information from the service across these devices.”
* Security features to encrypt password and user ID information.
    * “As a user, I want to know that my information is protected such as my password. The service and/or malicious third-parties should not be able to access my account credentials.” 

_Resource Management_



* Display area for capacity and availability of hardware sets.
    * “I need to see which hardware sets are available to know which ones to check out. It should not be possible to check out a HW set that is not available.” 
* Database to store and retrieve HW information.
    * See user story on “User information and project information database” in _User Management_
* Display area that shows the number of units of hardware sets the user wants to check out and later check-in.
    * “I need a simple GUI that provides relevant information about what hardware I currently have checked out and what hardware I may want to check out at that moment”

_Data Management_



* Display area for the public datasets available for download.
    * “As a user, I want to know the format of the data that I am downloading beforehand. This allows me to easily develop a parsing program for the needs of my project.”
* An option to download each dataset as a .zip file.
    * “As a user, I want the dataset in a compressed format so that it won’t take a lot of time to download. I would also want it in a format that I could easily decompress when need be. This would allow me to easily share the dataset with others with the knowledge that they can open it themselves.”


# R1-3: High-Level Sketch

**Data Flow Sketch:**

API calls, database to application, application to end-user.

<a href="https://ibb.co/3kTHRRt"><img src="https://i.ibb.co/pn1phhC/Blank-diagram-1.png" alt="Blank-diagram-1" border="0"></a>



**GUI Mockups**

_Log-in Area:_


    

<a href="https://imgbb.com/"><img src="https://i.ibb.co/hKFPP8N/gui4.png" alt="gui4" border="0"></a>


<a href="https://imgbb.com/"><img src="https://i.ibb.co/BL5KtM0/gui3.png" alt="gui3" border="0"></a>


_Project Management & Creation:_


    

<a href="https://imgbb.com/"><img src="https://i.ibb.co/k8tZJmN/gui2.png" alt="gui2" border="0"></a>



    

<a href="https://imgbb.com/"><img src="https://i.ibb.co/KLGhnd9/gui1.png" alt="gui1" border="0"></a>



# R1-4: Tools and Approach 

**Tools**



* Python: Creating objects to hold users and hardware sets.
    * PyTest: A unit testing modular approach to programming.
    * Django: Back-end web framework.
    * PyMongo: High-level Pythonic wrapper for MongoDB connectivity with back-end codebase.
* React.js: UI/UX and general front-end development.
* Heroku: Cloud hosting for remote application deployment.
* MongoDB: Database storage for items like usernames, passwords, projects, settings, etc.
* Github: Remote collaborative development.
* Jira: Issue and feature tracking board (Icebox in context of SCRUM).

**Approach**



* Build a simple website at first as POC.
* Build a stage for our GUI to place smaller components.
* Build a system with minimum requirements first and add on additional features later.
* Regularly meet to discuss progress and the next steps in the website development process.