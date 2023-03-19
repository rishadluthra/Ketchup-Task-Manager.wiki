_What was your testing strategy?_

_Our testing strategy was to create unit tests for each class first and then create integration tests based off how classes should interact._ 

_Identify the different tests that you were able to perform._

We performed unit tests on various portions of our code. At first, we created unit testing for our console application for the todo item class and the todo list class as well as the command factory class we created. Then we created unit testing for the entire service by creating unit testing for the ItemController, ListController and tests for creating, saving and deleting files alongside a test to set up an empty database.

For each of these tests, we use the AAA testing style. We arranged the variables, perform the tested action and then asserted the changes that should had been made. 

_What testing framework did you use? Did it support your strategy adequately?_

_We used JUNIT5 as our testing framework. It supported our strategy adequately as it generated the files with some boilerplate code for our unit tests for our testable classes._ 