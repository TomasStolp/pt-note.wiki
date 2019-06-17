# How'd we manage our project?

### Github project
After having worked with trello a lot and our teacher suggesting we use the built in project feature from Github, we decided to give it a go. The project mainly served as a to-do list for our member and keeping track of bugs and/or features that were yet to be handled. Although we didn't use a lot of the handy features which differentiates Github Projects from trello, it was still nice to have all of our things in one repository.

![projectboard](https://user-images.githubusercontent.com/43436118/59594989-36114700-90f5-11e9-9857-a5258544a082.PNG)

# Branches
Every feature, fix and document has it's own branch. This ensures errors are kept in check and the code is easy to merge.
Our branches use the following structure:
"Type of branch"/"name of fix/feature/document"

We also make use of a "dev" branch where we can push our working code before we merge it with the master branch which is live on heroku.

Our dev and master branch are both protected. A protected branch requires a review from another collaborator before the code can merge with the other branch. This prevents merge conflicts and code that still needs work from entering our main branches.

# Routing
At the start of our project, all of our routes and server-side javascript were in one file. This was a huge burden when it came to collaborating due to massive merge conflicts. After a few of said merge conflicts we decided to rewrite our code to use modular routes. This allowed collaborators to create their own seperate route files, which also kept errors manageable and our code much cleaner with fewer merge conflics. This proved to be one of the most valuable aids to our productivity.