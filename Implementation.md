**What software development practices did you use, and why?**

We made use of all software development practices discussed in class (TDD/unit testing. continuous integration/deployment, pair programming, code reviews, refactoring) at various points in our sprints. We used all of them because we found each of them to be useful in different ways, although we made more use of some practices than others. 

**Are there practices that you found particularly effective? How did they help you meet your goals?**

We found refactoring and pair programming to be particularly effective. 

Over the course of our project, our codebase became increasingly bloated and could be difficult to navigate. This presented a challenge for us when trying to add new features or link different components or modules together. Periodic refactoring and creating wrappers to handle messy function calls helped us a lot in this regard. A good example of this was when we decided to separate out our code into multiple projects for better separation-of-concerns. This made it much easier for us to modify one aspect of our project (e.g., the web service) without worrying about its impact on the GUI or the business logic, for example.

Pair programming gave us a better understanding of the codebase, and was tremendously useful when one of us was "stuck" on an issue - just having an extra set of eyes can make a huge difference! 

**Are there practices that didn’t work well for your team? If so, what do you think went wrong? Why are they not suitable for your particular project?**

Since our application was heavily dependent on the GUI, TDD and unit testing were somewhat less relevant than they might have otherwise been (as discussed in class, it is quite tedious and generally not worth the effort to make tests for a GUI in this course). We also found making unit tests to be quite cumbersome given the pace at which we needed to work. If  we were able to roll out features more slowly, then TDD would have been more useful.

Code reviews, while tremendously useful, would have also been more useful had our pace been slower, since then we would have been able to take more time to verify the quality and consistency of our code.