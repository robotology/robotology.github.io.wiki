
# General Decisions

**IFI Days will recur every two weeks on Thursday**. We have a dedicate [**Slack channel**](https://icub-facility.slack.com/archives/ifi-days) to track IFI activities with an attached [**Google Calendar**](https://calendar.google.com/calendar/embed?src=8mpk762nctk867608ds4e3t57k%40group.calendar.google.com&ctz=Europe/Rome) for triggering notifications.

We have also an active community on [![iCub Research](http://ssl.gstatic.com/images/icons/gplus-32.png)](https://plus.google.com/u/0/communities/116897884020660435466?prsrc=3).

- We set up the following hierarchy for IFI contributors:
    - [**IFI Younglings**](https://github.com/orgs/robotology/teams/ifi-younglings)
    - [**IFI Padawans**](https://github.com/orgs/robotology/teams/ifi-padawans)
    - [**IFI Knights**](https://github.com/orgs/robotology/teams/ifi-knights)
    - [**IFI Masters**](https://github.com/orgs/robotology/teams/ifi-masters)
- We did some brainstorming coming up with decisions regarding:
    - How **masters** and **knights** could improve the impact of IFI Days.
    - How **padawans** and **younglings** can be trained to help.

## For Masters and Knights

- Agree on a development work plan (our big picture for the YARP/iCub future) to prioritize specific tasks and focus our efforts.
- Specify [**Robotology Maintainers**](Robotology-Maintainers) (:pencil2: yet to be filled in).
    - The **maintainer has the responsibility** to manage the issues and to get them done (or explain why he `wontfix` or he will `delay`) in a **reasonable amount of time** (✅ 3 weeks max).
    - We can **rotate the responsibilities** among the maintainers on specific components/repositories, whereas other core components will benefit from a stable management.
- Standardize the use of tools.
    - Be uniform and strict in the use of **GitHub labels** (refer to this [proposal](../issues/10)).
    - Start using [**`robotology.github.io`**](https://github.com/robotology/robotology.github.io).
- Apply further our [**Robot Testing Framework**](http://robotology.github.io/robot-testing/index.html)
    - Give higher priority to **system tests** (e.g. demos).
    - :pencil2:...
- Finalize work on **iCubGazebo** in order to fully supersede **iCubSim**.
    - [**This list**](https://github.com/robotology/gazebo-yarp-plugins/issues/132) tracks what is still missing to achieve feature parity.
    - We need to appoint a **Project Manager** ([**@randaz81**](https://github.com/randaz81) seemed to have an idea).
- **Techies** will be involved also in **demos' development**.

## IFI Academy

- **Don't pay effort in preparing training** beforehand.
- Write up an **agenda** for the upcoming event.
- Aim to keep frontal lessons at minimum while **favoring collaborative environment**.
- Reserve 📔**2 hours to training** within each event.

### Training **Younglings**
- Welcoming: **check prerequisites** (e.g. C++, compilation steps...) and [**AOB**](https://docs.google.com/document/d/1AbbsKKDj0IKaD6USpnbxYye0QGlZ7wmbuX_KTiBwtJg/edit) (thanks [**@traversaro**](https://github.com/traversaro)).
- Pointing to **tutorials**:
    - [Ubuntu: A beginner's Guide](http://www.makeuseof.com/tag/ubuntu-an-absolute-beginners-guide).
    - [Ubuntu: Master the command line](http://ryanstutorials.net/linuxtutorial/commandline.php).
    - [Tutorial on C++](http://www.cplusplus.com/doc/tutorial).
    - [Guidelines to maintain better code](https://bettercodehub.com).
    - [Learning Git](http://learngitbranching.js.org).
    - [Try Git](https://try.github.io/levels/1/challenges/1).
    - [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf).
    - [Interactive Git Cheat Sheet](http://ndpsoftware.com/git-cheatsheet.html).
    - [The complete guide to Git](https://git-scm.com/doc).
    - [Hello World in GitHub](https://guides.github.com/activities/hello-world).
    - [Git and GitHub learning resources](https://help.github.com/articles/git-and-github-learning-resources).
    - [CMake](https://cgold.readthedocs.io/en/latest/overview.html).
    - [Yarp](http://www.yarp.it/tutorials.html).
    - [iCub](http://wiki.icub.org/iCub/main/dox/html/icub_tutorials.html).
    - :pencil2:...
- How to trim (survive) [GitHub notifications](https://help.github.com/articles/managing-notifications) 🔔. Disabling them all is not an option 😏
- Giving **assignments** to complete within [vvv-school](https://github.com/vvv-school) classrooms.
- **Padawans will be tutoring** younglings.

### Training **Padawans**
- Solve specific issue (or _virtual one_ to ease the training) together as in **exam-like context**.
- Reinforce how to **use tools**: labels, trim notifications, mentions, best practices...
- Once training is over, knights and masters will **start assigning padawans issues** that will be **due in ✅ 1 week**.

## Assigning Robo-chlorians

We could measure the quantity and quality of IFI contributions by weighting the numbers of open/closed issues/PR that have been created/assigned/involved.

The resulting **robo-chlorians will be used to promote contributors to higher ranks**.

To compute robo-chlorians, use the script [**`robo-chlorians.sh`**](../blob/master/scripts/robo-chlorians.sh).