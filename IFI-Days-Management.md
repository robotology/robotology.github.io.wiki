
### General Decisions

>- **IFI Days will recur every two weeks on Thursday**. Please take note on your Calendar.
>- <i class="icon-check"></i>We set up the following hierarchy for IFI contributors:
	- [**robotology/ifi-younglings**](https://github.com/orgs/robotology/teams/ifi-younglings)
	- [**robotology/ifi-padawans**](https://github.com/orgs/robotology/teams/ifi-padawans)
	- [**robotology/ifi-knights**](https://github.com/orgs/robotology/teams/ifi-knights)
	- [**robotology/ifi-masters**](https://github.com/orgs/robotology/teams/ifi-masters)
>- We did some brainstorming coming up with decisions regarding:
	1. How **masters** and **knights** could improve the impact of IFI Days.
	2. How **padawans** and **younglings** can be trained to help.

### 1. For Masters and Knights

>- Agree on a development work plan (our big picture for the YARP/iCub future) to prioritize specific tasks and focus our efforts.
>- Specify [**Robotology Maintainers**](https://github.com/robotology/robotology.github.io/wiki/Robotology-Maintainers) (<i class="icon-pencil"></i>yet to be filled in).
	- The **maintainer has the responsibility** to manage the issues and to get them done (or explain why he `wontfix` or he will `delay`) in a **reasonable amount of time** (<i class="icon-pencil"></i> 3 weeks max).
	- We can **rotate the responsibilities** among the maintainers on specific components/repositories, whereas other core components will benefit from a stable management.
>- Standardize the use of tools.
	- Be uniform and strict in the use of **GitHub labels** (refer to this [proposal](https://github.com/robotology/robotology.github.io/issues/10)).
	- Start using [**`robotology.github.io`**](https://github.com/robotology/robotology.github.io).
>- Apply further our [**Robot Testing Framework**](http://robotology.github.io/robot-testing/index.html)
	- Give higher priority to **system tests** (e.g. demos).
	- [**@pattacini**](https://github.com/pattacini) will start adding tests on **Cartesian controllers**.
	- <i class="icon-pencil"></i>...
>- Finalize work on **iCubGazebo** in order to fully supersede **iCubSim**.
	- [**This list**](https://github.com/robotology/gazebo-yarp-plugins/issues/132) tracks what is still missing to achieve feature parity.
	- We need to appoint a **Project Manager** ([**@randaz81**](https://github.com/randaz81) seemed to have an idea).
>- **Techies** will be involved also in **demos' development**.

### 2. IFI Academy

>- **Don't pay effort in preparing training** beforehand.
>- Write up an **agenda** for the upcoming event.
>- Aim to keep frontal lessons at minimum while **favoring collaborative environment**.
>- Reserve <i class="icon-pencil"></i>**2 hours to training** within each event.

#### 2-a. Training **Younglings**
>- Welcoming: **check prerequisites** (e.g. C++, compilation steps...) and [**AOB**](https://docs.google.com/document/d/1AbbsKKDj0IKaD6USpnbxYye0QGlZ7wmbuX_KTiBwtJg/edit) (thanks [**@traversaro**](https://github.com/traversaro)).
>- Pointing to **tutorials**:
	- http://learngitbranching.js.org.
	- https://try.github.io/levels/1/challenges/1.
	- https://cgold.readthedocs.io/en/latest/overview.html.
	- http://www.yarp.it/tutorials.html.
	- http://wiki.icub.org/iCub/main/dox/html/icub_tutorials.html.
	- <i class="icon-pencil"></i>...
>- **Padawans will be tutoring** younglings.

#### 2-b. Training **Padawans**
>- Solve specific issue (or _virtual one_ to ease the training) together as in **exam-like context**.
>- Reinforce how to **use tools**: labels, trim notifications, mentions, best practices...
>- Once training is over, knights and masters will **start assigning padawans issues** that will be <i class="icon-pencil"></i>**due in 1 week**.

### 3. Assigning Kudos

We could measure the quantity and quality of IFI contributors by weighting the numbers of open/closed issues/PR that have been created/assigned/involved.
The resulting **kudos** will be used **to promote contributors to higher ranks**.

| GitHub Search Keys | Weighting Factors |
| :--- | :---: |
| [`user:robotology is:closed assignee:pattacini`](https://github.com/issues?utf8=%E2%9C%93&q=user%3Arobotology+is%3Aclosed+assignee%3Apattacini) | 16 |
| [`user:robotology is:closed -assignee:pattacini author:pattacini`](https://github.com/issues?utf8=%E2%9C%93&q=user%3Arobotology+is%3Aclosed+-assignee%3Apattacini+author%3Apattacini) | 8 |
| [`user:robotology is:closed -assignee:pattacini -author:pattacini involves:pattacini`](https://github.com/issues?utf8=%E2%9C%93&q=user%3Arobotology+is%3Aclosed+-assignee%3Apattacini+-author%3Apattacini+involves%3Apattacini) | 4 |
| [`user:robotology is:open assignee:pattacini`](https://github.com/issues?utf8=%E2%9C%93&q=user%3Arobotology+is%3Aopen+assignee%3Apattacini) | 4 |  
| [`user:robotology is:open -assignee:pattacini author:pattacini`](https://github.com/issues?utf8=%E2%9C%93&q=user%3Arobotology+is%3Aopen+-assignee%3Apattacini+author%3Apattacini) | 2 |
| [`user:robotology is:open -assignee:pattacini -author:pattacini involves:pattacini`](https://github.com/issues?utf8=%E2%9C%93&q=user%3Arobotology+is%3Aopen+-assignee%3Apattacini+-author%3Apattacini+involves%3Apattacini) | 1 |