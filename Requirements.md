# Project Description
The Computer Science department would like a web application that allows students to search for a listing of jobs that are within 100 miles from NMHU. For example, a user can see a listing of all jobs in the db within a 100 mile radius of NMHU. The application should show the listing of jobs and a marker on a map. A job is described as having a title, a salary, and location (latitude, longitude). The application should have a menu containing: a) access to all the jobs in the db as a list, b) access to a page containing a subset of jobs, c) the homepage


### FUNCTIONAL REQUIREMENTS (what the program should do?)
* Robustly present jobs individually, as a list, and in a 100 mile radius.
* Jobs must have a Title and a Salary listed.
* A Menu to Navigate the application

### USABILITY REQUIREMENTS (what the program should look like?)
* Ease of Navigation
* Use of Bootstrap
* Accurately present jobs on the map

### RELIABILITY REQUIREMENTS (how reliable the system should be?)
* Reliably present jobs within a 100 mile radius.

### PERFORMANCE REQUIREMENTS (how efficient should the system be?)
* responsive inputs
* minimal latency
* crash prevention/handling

### SUPPORTABILITY REQUIREMENTS (how easy should the system be to support?)
* Write tasks for each programmer to complete
* Will only have to be supported till December 14th 2018

### DESIGN REQUIREMENTS (design constraints?)
* Home page
* Job listing page
* 100 mile radius Job with map page

### IMPLEMENTATION REQUIREMENTS (contraints on the way the software is built)
* Django Framework
* Leaflet
* Python/Html/Java
* Geopy

### NTERFACE REQUIREMENTS (interfaces with other systems?)
* Leaflet
* Geopy

### PHYSICAL REQUIREMENTS (hardware requirements?)
* Should function on relatively updated systems

### BASIC USE CASES (identify specific interactions with the system):
* Search for jobs within 100 miles
* Search Request for all jobs

### USER STORIES (identify use of the system from user's point of view):
* The user should be greeted with a home page
* Should be able to navigate to a listing of all jobs
* Should be able to see jobs within 100 miles
