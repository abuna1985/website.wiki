# Vision For The Hack for LA Development Team

## Current Vision for the Hack For LA Website

The Goal of the current website is 2 outcomes:

1. Provide value-based impactful reasons to donate to Hack for LA
2. Recruit Designers, researchers (UX), developers (front-end/back-end/fullstack), and data analysts to volunteer their time to contribute to projects (website/etc)


## What I Would Hope You Get Out Of Being On This Team

### 1. An Inclusive and Professional environment

* I would like our team to provide an inclusive professional environment where you feel the ability to contribute at a level that is comfortable with you.
   * Even if you just do 2 pull request contributions (good first and second issue) and jump to a new team, I want to make sure this was a value-added experience that you can use in a job interview.
2. The freedom to explore and experiment with modernizing (ES6) current elements and building new ones with semantic HTML/Sass
    1. Our design system is not implemented, but it is because we have not really determined a standard for our elements (site components)
    2. With moving our repo to a dev environment, we now take back control of prototyping.
        1. My hope is that we can start prototyping within the dev team (with an understanding that 50%-75% may just not be added to the final site
        2. But this allows us to prototype functionality and provides design requirements to the design team that fit what we can create.
3. A clear understanding of working in GitHub and be comfortable working within a repo that has 10-20 people working in it simultaneously.
    1. VsCode has a git user interface that has forms/menus to complete adds/commits
    2. There is also GitHub Desktop that makes a graphical user interface (forms/buttons) instead of using the command line
    3. Some employers may prefer you to use the command line. Some employers don't care as long as you have contributions. This is more about what makes you feel comfortable while adding/committing/pushing to GitHub.   
  
## What is not working now?

1. Because we have many, many stakeholders (Project Managers from all the projects/Bonnie/Design), our priorities change every week
2. More than half of the issues within the `prioritized backlog` were made from previous teams/leadership. Before we incorporated more structure into our issues. Some may not be clear or even really helpful now.
    1. Ideally we need the following 3 issue types:
         1. Maintaining site features/update information (requests from outside project managers)
         2. Experimental prototyping(requests from tech lead)
         3. creating or recoding elements (site components - requests from tech lead, Bonnie, design)
3. We have a bit of documentation, but not enough to understand how to claim an issue, what to do after a good first issue or updated documentation on what our focus is.

## What can we do about it?


Good news. We as a dev team have the ability to make this a more practical and relevant experience

1. I am going to drop ownership of the design system implementation issue. 
     1. I have updated the issue to better see what needs to get done.
     2. I have let notes in specific issues with current CSS/JS roadblocks
     3. If anyone is interested in helping standardize elements (our site components)
          1. This means determining what needs to be in the base class styling for elements like buttons/cards/accordions
          2. This also means making sure the HTML is semantic and is web-accessible (meaning it can be used by tools that extend support to the user)
          3. From my experience, you're going to have to do some heavy research and prototyping. 
          4. If that sound like something interesting to you, pick up an HTML/CSS system redesign issue
               * System design JavaScript issues will be available after the step below is completed
2. I am going to create an issue to complete the following:
    1. Create a branch that incorporates a unit-testing library within Jekyll with testing commands
        1. We will also create documentation for creating unit tests, and light Test-Driven/Behavior-Driven Development concepts 
            * not required to write a test
    2. Issue to include a test for current JavaScript files
        1. Issues will have pseudocode tests that need to be converted to proper test functions (based on our documentation)
    3. Incorporate new test commands within a git pre-commit hook (possibly GitHub Action). 
        1. The goal will be for the test suite to run before the code is committed. If there is an error, it is provided to the committer and the commit is canceled.
    4. Updated issues to refactor to modern JavaScript and add an action to include unit tests

**NOTE**: Once unit testing is incorporated into our process, the JavaScript requirements will be more clear and the experience will fit more with what a front-end engineering team is doing.
**NOTE**: If anyone is interested in helping with these issues, please let me know and I will be happy for you to take the lead on an issue.

3. We are going to have a section in the Sunday meeting for celebrating wins like sending pull requests, updating features/creating page(s). I basically want to shout out for any contribution to the repo. 
    1. I am also going to do a weekly Slack message after the meeting celebrating wins.

4. I have added a card within the prioritized backlog that shows the top 3 issues by size label. I would like to go over the list on Sunday or Tuesday so everyone is aware of what the priority currently is.
    1. If you take an issue, please remove it from the card and I will replace it with another issue.
    2. I will also check 2-3 times a week to update the issues
        1. I am thinking about providing a slack notification when the card is updated

5. I would like to host office hours
    1. Monitor the #hfla-site channel/My DMs and be available for questions/talking out ideas/pair programming
    2. I was thinking Tuesday from 3 PM-7 PM and 8 PM - 10 PM
        1. I can do it on weekday mornings/evening or Sunday if there is a more preferred time.


**NOTE**: I want to remove the BDFL (Benevolent Dictator for Life) structure we currently have and create a more collaborative environment. But that takes buy-in from the whole team. That is why I want to create more Slack updates so everyone has access to our status as a development team. I don't making a meeting to hinder your ability to contribute.

If you have questions/comments/concerns/ideas feel free to [DM me on Slack](https://hackforla.slack.com/app_redirect?channel=UJML6CY49).

