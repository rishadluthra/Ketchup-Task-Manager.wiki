# Sprint 3 Release

November 18, 2022

This is the third release of our application. It involved completing the remaining core features.

This release includes the following functionality and updates

* Refactoring the directory structure to use multiple projects. 
* Initializing a web service to handle interactions between the client and the database 
  * Coming up with skeletons for possible requests 
  * Creating a controller and API endpoint for creating a new list 
  * Refactoring the add controller to use the web service
  * Creating the read, edit, and delete controllers  
* Creating a KTOR client for handling web service requests 
* Refactoring our date system to work correctly with the web service 
* Building functionality to complete, edit, and delete items in the GUI client 
* Synchronizing the API client with the GUI 

We faced significant issues in getting the installers to work properly with our multi-project build. Thus we were unable to complete them in time for this sprint, but this issue should be resolved for Sprint 4.

But as a proof of concept, here are the bat files (they don't work):
[app](uploads/51fae9043f68b7f15dbcb8f0e6dca590/app)

[app.bat](uploads/cb0a0d31ce1a7bd6f72db2d36c707fd0/app.bat)