## Development Progress
This week a lot of progress has been made in working with backend functionality. Our team has been having trouble with trying to run two queries concurrently so that data is gather from two tables and sent to the view at the same time. After spending much of the week looking at this issues and trying to design solution and test them. I was able to find a node module called "Async" that allows you to run progress in "Parallel". The reason for the issues was due to the way mysql runs its queries in nodejs, asynchronously. This this new module the problem was fix.

With the above fix. I was able to start developing the "details" view for all the locations. This also caused some trouble this week due to mysql. The way mysql returns the results of the queries was making it hard to get the data formatted in a way where one view could be used for all the different types of locations.

Forms have been finished. Validation has been applied to all the views including validation for data location points and navigation entrance point. We are having some trouble with all the location showing up on the map and not being floor specific but that was due to some functionality. being left out. 

We have also updated the NUC to the current version of the project. This took sometime todo because the team did not realize  the difference in database schema. 