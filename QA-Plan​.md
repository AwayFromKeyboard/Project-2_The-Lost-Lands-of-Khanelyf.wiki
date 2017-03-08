Quality Assurance's duty is not only to ensure the final product's quality, but to ensure the team's proper functioning to minimize errors during the game's development.

Objectives going through development
------
QA's main objectives are as follows:
* To deliver a final stable build through consistent -and stable- releases
* To thoroughly test both internally and externally the game in search of the best formula for fun.

To ensure the first point our team is going to follow the [GitFlow](http://nvie.com/posts/a-successful-git-branching-model/) model: every new feature in the game will be dealt with isolatedly in their own branches and pulled onto _**develop**_, which in turn will branch out to release branches, where the code will be tested and bugfixed, later to be pulled onto _**master**_, where our final product will be completely, bug free, delivered.

Given the nature of our project, QA's efforts will be focused on stabilizing during the pre-Alpha period, this will help the project remain very solid and stable through until Alpha comes, where QA will be focused on the fun aspect of the game mostly.

Issues during the game will be classified (and then dealt accordingly) following the next rules:
* **Issue type A**: Game crashing, it has the highest priority and should be detected and dealt with during feature development, prior to release preparation.

* **Issue type B**: Feature is not working as intended (e.g. controls not working), the game is not running as it was expected to.

* **Issue type C**: Minor issue, cosmetic or non game altering glitch.

Testers _should_ try to reproduce the bug before submitting an issue through GitHub.

Our Workflows
----
These are our team's workflows for our development, all accordingly to GitFlow, it is worth mentioning that when they mention QA Approval this both means that the code is stable and bug-free, firstly our bug fixing workflow:
![](http://i.imgur.com/41xvqCf.png)

This is the development workflow during pre-Alpha:
![](http://i.imgur.com/dp6Naoe.png)

And this is the WorkFlow for Playtesting after Alpha:
![](http://i.imgur.com/Z19CatT.png)

