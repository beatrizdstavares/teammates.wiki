#  [TEAMMATES](https://github.com/beatrizdstavares/teammates)


## Table of contents
1. [Introduction](#introduction)
2. [Candidate issues](#issues)
3. [Development Workflow](#workflow)
4. [High Level Architecture](#architecture)
4. [Chosen Issues](#chosenIssues)
  1. [Issue 1](#issue1)
  2. [Issue 2](#issue2)
5. [Project Maintainability Status](#status)

#### **What is [TEAMMATES](http://teammatesv4.appspot.com/)?** <a name="introduction"></a>
TEAMMATES is a free online tool for managing peer evaluations and other feedback paths of your students. It is provided as a cloud-based service for educators/students and is currently used by hundreds of universities across the world.

TEAMMATES was designed by a team of teachers and students, for teachers and students. It aims to provide a powerful peer feedback and peer evaluations mechanism with a very high degree of flexibility.


![Teammates](teammates.png)


#### **How important it is?**
TEAMMATES won the Grand Prize at the OSS Awards World Challenge 2014 and was selected as a mentoring organization for Google Summer of Code Program (2014, 2015, 2016, 2017) and Facebook Open Academy Program (2016).

TEAMMATES has been presented, and well-received, in education-related conferences such as the International Conference on Software Engineering Education and Training (CSEET), the International Conference on Teaching and Learning in Higher Education (TLHE), the EDULEARN13 Conference (Spain), and the Tel2013 Symposium (Singapore).

#### **How alive is the project?**
TEAMMATES community is growing fast, spanning over 200,000 users from over 1,600 universities from many countries across the globe.

- The project started on 2010, on the 2nd of October, and has been steadily growing.

- It currently boasts over 1k stars on GitHub and has an active community of 426 contributors.


![contributions](alive.png)

- To date, it has over 4013 closed pull requests, 2,1k forks, and over 5752 closed issues.
Since we started working on Teammates, the GitHub project has been updated almost every day, what make us think that it is still very active.

#### **Are there many issues to fix?**
At the moment, the project counts with 235 open issues. There is available several documentations for the contributors to learn how to proceed.

####  **Is the project in a development phase or maintenance/evolution phase?**
TEAMMATES is on a maintenance/evolution phase, there were already 182 releases.

####  **Technologies Involved**
TEAMMATES runs on the Google App Engine, using cutting edge cloud technologies and benefiting from the same systems and infrastructure that power Google's applications.

Languages:

![languages](languages.png)

Frameworks:
- Angular
- Node.js
- Package managers (npm)


##  **Candidate issues** <a name="issues"></a>
-	Rich text box: Unable to put text box in focus when clicked anywhere but the top-most line of the box ([#9705](https://github.com/TEAMMATES/teammates/issues/9705))    
-	Student Enroll Page: Refresh the existing student panel after enrollment. ([#9663](https://github.com/TEAMMATES/teammates/issues/9663))    
-	Modal: Clicking a link in the navbar while a modal is open does not close the modal ([#9836](https://github.com/TEAMMATES/teammates/issues/9836))    
-	Modals: Move modals to the center of the page ([#9767](https://github.com/TEAMMATES/teammates/issues/9767))    
-	Instructor: view results: fix incorrect labeling of 'Expand Students' button ([#8442](https://github.com/TEAMMATES/teammates/issues/8442))    
-	Combine table action buttons into a dropdown ([#9830](https://github.com/TEAMMATES/teammates/issues/9830))    
-	Feedback Session Page: Remind modal not show instructor involved ([#9764](https://github.com/TEAMMATES/teammates/issues/9764))    
-	Feedback sessions with + in their name get replaced by ' ' when requested ([#9673](https://github.com/TEAMMATES/teammates/issues/9673))    
-	Instructor: Add cancel button when editing an existing session. ([#9495](https://github.com/TEAMMATES/teammates/issues/9495))    
-	Instructor: Course Edit Page: Blinking tooltip upon hover ([#9531](https://github.com/TEAMMATES/teammates/issues/9531))    
-	Instructor set non-visible feedback session is visible to students ([#9630](https://github.com/TEAMMATES/teammates/issues/9630))    







##  **Development Workflow** <a name="workflow"></a>

The image below represents the development workflow that should be follow on this project.

![workflow](workflow.png)

This workflow was followed rigorously beginning with the fork and ending with the pull request.

The lifecycle of the issues and correspondent roles is also represented below.


![lifecycle](lifecycle.png)


##  **High Level Architecture** <a name="architecture"></a>
The issues chosen to develop were both on the UI (browser). Angular (Typescript) was the main framework that was used to fix both issues.

![architecture](architecture.png)


The next images show how the user interface is connected and divided and how the browser interacts.

![ui](ui.png)

![ssd](uissd.png)


##  **Chosen issues** <a name="chosenIssues"></a>

### ([#9705](https://github.com/TEAMMATES/teammates/issues/9705))- Rich text box: Unable to put text box in focus when clicked anywhere but the top-most line of the box <a name="issue1"></a>


#### **Issue description & Requirements**

This issue is labeled as a bug, it consists on a problem of the student user interface at submit feedback view. The edit text box does not allow the student to type any comments if he tries to click on the bottom of the container.  The rich text editor only appears when the student clicks on the first row of the edit text container.

![issue](issueclick.png)

![richtextissue](issuerichtext.jpg)


**Steps to reproduce**
1.	[Run](https://github.com/TEAMMATES/teammates/blob/master/docs/development.md#development-guidelines) the application  
2.	Sign in as an administrator
3.	Create an instructor
4.	Log in as an instructor
5.	Create a new course
6.	Enroll students to that course
7.	Create new feedback session starting is a nearby future (so you can test it right away)
8.	Add open questions to be available for students
9.	Save changes
10.	Sign in with one student email that you added to the course
11.	Submit feedback - Go to any rich text box e.g in an essay type question of a feedback session
12.	Click the bottom part of the text box (nothing happens – that is the issue)

In case of doubt watch this [video](https://www.youtube.com/embed/mDtfmNmRwBM?autoplay=1&rel=0).

| Expected behavior        |    Actual behavior         
| :-------------: |:-------------:|
| The text box is in focus and user can input text. User should be able to click anywhere within the box.    | Text box is not in focus. To put the text box in focus, the user must click the top-most line of the box.|





Simulating this issue is not straightforward. For that reason and because of the flow of actions necessary before getting to the main issue there was a need to understand the workflow of the user interface features.

The follow model represents the relationship between the main classes that have an impact simulating this issue.

![model](model.png)

As it was mentioned before, the issue appears when the student tries to give an answer to the questions that were made by the instructor in one feedback session. So, to simulate this issue, two different roles (student and instructor) and one course with at least one feedback session are needed.

#### **Main features underlying the issue**

-	Create tutors and courses

The application allows you to add more instructors (e.g. co-lecturers, visitors, tutors, etc.) to your courses and give them different access levels.
-	Enroll students into a course

You can also enroll the students in one course by download their data or fill with their personal information as the email. (this one is required to proceed).
-	No signup required for students

Students can submit responses and view published responses using the unique links TEAMMATES emails them, without having to login or signup.

If they login to TEAMMATES using their Google accounts (optional), they can access all TEAMMATES courses in one page and access even more features such as setting up profiles.
-	Create feedback sessions /Team peer evaluations

Once you have a perfect set of questions (supports different question types) configured for a session, you can reuse those questions later, without needing to configure the same questions from scratch again.

TEAMMATES also provide some session templates to choose from.

Have a team project in your course? Set up a 'team peer evaluation session' for students to give anonymous peer feedback to team members.

Then, as a student you can submit the feedback by filling the report on a feedback session (ISSUE).
-	Flexible feedback paths

You can choose the feedback giver and receiver e.g. students in this course, team members, etc.
-	Publish collected responses/ visibility control

If you plan to publish the responses collected, you can set the visibility level for each question i.e. who can see the

(i) response text,

(ii) the identity of the feedback giver, and

(iii) the identity of the feedback receiver.



#### **Source code files and how to find them**

After a lot of research on the project files, an inspection of the html website and search on internet the origin of the issue was found.

The first step token to facilitate the search of the origin of the issue in the source files was inspecting the html edit container of the website like this:

![html](html.jpg)

After this step we could find the files and code fragments **indirectly** involved with the issue:

**Path**: teammates /src/web/app/pages-session/session-submission-page
 - question-submission-form.component.html

 ![tm-text-question](tm-text-question.jpg)

- question-submission-form.module.ts

 ![question-submission-module](question-submission-module.jpg)

Once found the RichTextEditorModule we could find the component and which plugin was being used to edit the container **(tinyMCE)**.

**Path**: teammates\src\web\app\components\rich-text-editor\
 - rich-text-editor.module.ts

 ![rich-module](rich-module.png)



-	rich-text-editor.component.html

 ![rich-component-html](rich-component-html.png)

Files and code fragments **directly** involved with the issue:

The final step to find the issue was learn about the tinyMCE plugin and how to [set it up](https://www.tiny.cloud/docs/general-configuration-guide/basic-setup/). The tinymce.init was found on the:

**Path**: teammates\src\web\app\components\rich-text-editor\rich-text-editor.component.ts
- rich-text-editor.component.ts

 ![rich text component](component.png)


After this specific research we found out that this problem was common not only on the submit feedback view but also in all views that used this component (rich text).

#### **Design of the fix**
When the error was localized the next step was learning how to fix it.

The Selector configuration is required for TinyMCE integration. Selector configuration uses CSS selector syntax to determine which elements on the page are editable through TinyMCE.

TinyMCE visually replaces the selected element with an iframe (the editable content area) and the UI elements (such as toolbar, menu bar, and status bar).

The following example replaces all ‘textarea’ elements on the page with TinyMCE instances:

![tiny init](selector_init.png)


The lack of a **selector** in the init method of the rich-text-editor.component.ts was the reason why the issue existed.

Therefore, we research and tested what was the right element to assign to the selector and we found out that was the ‘editor’ container as shown below.

![edit field html](selector_edit.jpg)


The image below is a state machine diagram to help on illustrating the plan to fix the issue.

![state machine diagram](stateMachine.jpg)


#### **Fix source code**
Finally, the change made that fixed the bug was done on the source code, assigning the selector to the right element.

![Source code](sourceCode.jpg)


#### **Results**
This process fixed all the editable containers with the same issues and now it is possible to click anywhere in the container and write inside it.

![Results](result.jpg)

#### **Submit the fix**
Finally, the fix was submitted as a [pull request](https://github.com/TEAMMATES/teammates/pull/10032).

![Pull request](pullRequest.png)

![check](check.png)

##  <a name="chosenIssues"></a>

### ([#9836](https://github.com/TEAMMATES/teammates/issues/9836))- Modal: Clicking a link in the navbar while a modal is open does not close the modal <a name="issue2"></a>

#### **Issue description & Requirements**

This issue is labeled with the following tags: a-UIX and c-Bug, where it implies that that is a defect on the user interface that will directly affect the user experience.

We are facing a consistent problem every time the user enters a page and, when clicks somewhere that triggers a modal window to appear, that window will persist if the user change from the current page to another, clicking on any link from the navigation bar. If the user clicks outside the element of the modal on the page, it dismisses the window; however, any click on the navigation bar will not trigger the same behavior.  

**Steps to reproduce**
1. [Run](https://github.com/TEAMMATES/teammates/blob/master/docs/development.md#development-guidelines) the application;

2. Sign in as an administrator;

3. Create an instructor (registering and approving);

4. Log in as an instructor;

5. Go to the ‘”course” page (could be any other page that triggers modals);

6. Click on the “delete” button on any student of the table (could be any other button that triggers a modal to appear);

    a. Open the confirmation modal.

7. Go to any other page (by clicking on any other link from the navigation drawer, including switching from the instructor pages to student pages);

    a. Confirmation modal does not disappear.

      | Expected behavior        |    Actual behavior         
      | :-------------: |:-------------:|
      | The modal is dismissed.     | The modal is not dismissed. |

#### **Main features underlying the issue**

The pages that allow modals windows to appear are:

* Student list page;

  * When removing a student from a course.

* Course page:

  * When deleting a course.

* Instructor home page:

  * When deleting a course,

  * When saving a course.

* Session page:

  * When deleting a session;

  * When publishing the responses of a session;

  * When removing the responses of a session.

* Home page:

  * When deleting a session;

  * When publishing the responses of a session;

  * When removing the responses of a session.

* Switching from instructor view to student view and so on.

#### **Source code files and how to find them**

The source code files required for this issue are:

1. The page component that serves as a baseline for all pages of the application and where the closing modals method (explained in the next section) is going to be implemented.

  **Path:** Teammates/src/web/app/page.component.ts

2. The page html that provides the basic layout for all pages and where it will be placed the closing modals method (explained in the next section) for click event triggering.

Usages of the “routerLink” directive lines are crucial for the fix of this bug:

![Design](path1.PNG)

  **Path:** Teammates/src/web/app/page.component.html

#### **Design of the fix**

This issue has two underlying scenarios that need to be considered.  

On a web platform, the navigation drawer is composed by a set of links horizontally displayed and, on the right upper corner, there is a drop-down menu that will display a set of links (for instance, logout). If the user is logged in as an instructor, he can switch his/her view by accessing the drop-down menu and clicking the page he wants to access, in this case the student page. One important feature is that triggering the drop-down menu to appear should not dismiss the modal, because the user may not want to actually access anything through it and return to what he/she was doing instead. Only clicking on the links should dismiss any modals active.

![Design](web.PNG)

For mobile platforms, these links are displayed only via a drop-down menu, accessed through the commonly called “sandwich” icon, which is also the case if the screen is reduced enough on web platforms.

![Design](mobile.PNG)

The links of the navigation bar are split into two sections: the ones displayed horizontally that are directly accessible and the ones gathered in the drop-down menu.

To fix the issue it is required to understand how and where the modal is being called on the source code, for instance, how is made the linkage between its items and the modals. The following excerpt code is an example of a display of items on a drop-down menu.  

![Design](exemple_drop-down-menu.PNG)

The “routerLink” directive is used to bind the item with its own url, which will allow internal application routing. As it is implemented, once the link is clicked it will happen two things: 1) the current page will be redirected to the url provided by the “childItem.url” attribute and 2) the method “toggleCollapse”, which is a straightforward method to toggle the “isCollapsed” property, will be executed.

Therefore, it is needed a way of closing the modal when a click on one of the items occurs. A simple implementation involves attaching one more method to the click event that will execute together with the “toggleCollapse” method already defined. This method will close all active modals and allowing the user to have a clean swipe to another page.

Nevertheless, there is a concern to be taken into account. This new method will need to be strategically executed. It is important to filter only the router bindings and not all click events or else one click to appear the drop-drown menu and the user will have the current page modal swiped out.

The following activity diagram represents the flow of a sucessful scenario for this bug fix:

![Design](activity_diagram.PNG)

#### **Fix source code**
To fix the bug the following code was added:

1. Implementation of the close modal method (in page.component.ts) that will check if there are any active modals on the current page and dismiss them:

![Fix Source Code](closeModal.PNG)

2. Method added (in page.component.html) on the click event of each router link directive usages:

* Drop-down menu for mobile platform and smaller sized screens;

![Fix Source Code](drop-down-menu_web2.PNG)

* Horizontal navigation bar items;

![Fix Source Code](horizontal-nav-bar1.PNG)

* Drop-down menu for web platform;

![Fix Source Code](drop-down-menu_web.PNG)

#### **Results**

Following the activity diagram of the successfull case scenario for this issue, here is the result when we switch pages:

1. Accessing the "courses" page and delete course:

![Results](Teammates1.png)

2. Access another page, the "sessions" page and notice that the confirmation modal disappears:

![Results](Teammates2.png)

#### **Submit the fix**
Finally, the fix was submitted as a [pull request](https://github.com/TEAMMATES/teammates/pull/10035).

![pull request](pull_request.PNG)

Although the pull request successfully passed on all checks for static analysis, it needs to still be reviewed by the reviewers of this project, that will then approve or not accordingly with the quality standards and measurements.

![pull request](check1.PNG)

The pull request was reviewed by two core developers of TEAMMATES and was successfully merged into the master branch.

![pull request](check_2.PNG)

## **Project Maintainability Status** <a name="status"></a>

#### **Effort to fix the faults**
This project is well supported by documentation; however TEAMMATES can already be consider a legacy system, with many contributors and has a complex code base. At first glance, even though the organization of the code is well defined and understandable, one major inconvenience about it is the navigation. Trying to learn the functionality and skeleton of the system is harder when there are multiple nested folders with multiple files.

Luckily, this issues tackled code files that were general to the application and not specific to one page. Both functionalities were propagated through all the pages, demonstrating a higher level of abstraction. As mentioned, by modifying few code files, the fix was propagated to the rest of the application rather than correcting the issue page by page which would be very exhausting and time consuming.

1. [Issue 1](#issue1)

Effort : 1 Developer/3 days

The most difficult part to solve this issue was get to know the projects and find the classes where the issue was. It took one day to do the setup process and then run the application to reproduce the fault. The proccess to reproduce the issue is also long and not so straightforward, so it was divided by the first and second day. In the second and third day the problem was find how to solve it, there was a need to search on the internet for more documentation about the plugin that was being used. The last step was search on the html page for the right component to make the correct the fault.

The effort and the impact of the change was medium because it did not directly affect any main use case, however, it was a high priority fix regarding the UI-X. The users can not write any comments if they click on almost all of the container field, the bug only allows users to edit the field if they click on the first line on the top. This was really an inconvenience to the users that don't have any indications to click on the top of the field to write the comments. This problem makes it impossible to submit the feedback if the fields are empty.


2. [Issue 2](#issue2)

Effort : 1 Developer/3 days


To keep everything updated and understandable, the core team of TEAMMATES defined a restricted process of fixing an issue, going from simply assigning an issue to a contributor to merging the fix to the master branch. Despite having everything well documented, contributors still need to formally follow all rules for submitting a fix or else the pull request might not even get reviewed.

Reproducing the issue and the fix itself didn't take too long (it was also easy to understand the problem), but learning what needed to be corrected, running the project (it wasn't quite easy as it might seem) and following the formal steps to submit the pull request were more considerable.

Although this issue didn't affect directly any main feature of the system, it was quite handy to have it fixed because of the inconvenience it gave to any user, so it was a fix with high priority regarding the UI-X but a medium effort issue.

#### **Quality level of knowledge artifacts - Likert-scale (1 to 5)**


 **Documentation** - 4

The documentation had a full range of themes, regarding developers the main documents are about :
* The project vision, challenges, and principles from a developer's perspective.
* The glossary of terms used in the project.
* Software Design - Architecture, APIs, etc.
* How to set up the developer environment.
* Development guideline - how to work with your own copy of TEAMMATES.
* The workflow/process to follow when contributing to TEAMMATES.
* Developer Troubleshooting Guide
* How the issue tracker is used - issue lifecycle, issue labels, etc.
* Contributor Orientation Guide -  This document describes what you need to know/do to become a contributor.

However, the organization of the documentation was not the best because it was stored in different places like the wiki and the docs folder on the source code. Because of this, we assigned 4 to the documentation artifact, is not a 5 yet but it covers the main topics.

An user manual with the different features by roles and a use case diagram would be interesting to add to this repository, since there is a video on their website showing some features but there is no documentation about this in the docs folder.

Relatively to the project set-up guidelines, there should be some support for possible errors that may occur, instead of having to loose time and spending effort by searching the problems' solutions on the web. Instead of including only the successful scenario, instructions between the guidelines to fix common problems, for instance, with Node.js (and the other technologies involved), should be added to the documentation.    

 **Source-code** - 4

Overall, the source code is organized. We have the following folders: client side, e2e (end-to-end testing), the main (with main java code files), test and web side. We analysed the application on web platform with more caution since it contained the code-related to our issues, so we could learn more about it. 

This artifact received a 4 out of 5 because of its organization and code quality, which was also expected because, as mentioned before, this is a project with good quality documentation and part of it describes the good practices and how to reproduce good quality code:

* Maintainable and simple;
* The style must be equivalent for any code file (indentation);
* Comments are welcomed when the code is not self-explanatory (must be well written as well with appropriate tags);
* The terminology should be understandable by all;
* Every change or task should be registered on the issue tracker;
* Every change on the project is reviewed.

However the navigability of the code files is a little inconvenient since this project has a large code base it gets really confusing to find the certain code files we need to modify. For instance, if we had a more issue-specific code files we needed to tackle or simply we needed to understand where the malfunction comes from, it would get really difficult and time consuming from trying to get from maybe a hundred to 1 file. Thus, each single page has its own code, having the presence of inheritance between classes.

Adding a guide of how the source code is organized would be a significant improvement and useful not also for newcomers who don't know anything about the code but also to core developers and contributors to guide when they need to switch from different contextual areas.

 **Community support** - 4

The community support is quite good. The project has some good practices regarding how to get started with the project, how to submit pull requests and how they are handled. The issue tracker is also handy since this is an open-source project with many contributors and when there is the need of submitting tasks, developers can use the issue tracker and document them with the correct format. When an issue is submitted, anyone can comment on it, asking for more details or discussing on the possible changes. After submitting a pull request with the changes, the core developers will manage the revision.

From our experience with this project, the community is active. There is plenty of interaction and comments on the issues. When we submitted the pull requests, the core developers started the revision, thus it took a little while and even though the second issue was started a few days later than the first, it was faster to be reviewed and got merged into the master branch while the first issue is still under revision and didn't get any feedback in the first days after submitting. The feedback system exists but the time it takes is not consistent. Another problem is that not any code is merged into the master branch and only core developers of the project can review the pull request which is understandable because there are quality standards to follow; however, if the review system would be more methodical, maybe by splitting the developers into groups and assign them to a certain number of issues and manage from there or even integrating a review tool to increase the efficiency, maybe the feedback would be faster. Assign these review and quality validation tasks to more core developers or prioritize these taks, to avoid the delay that affects the contributors' work, would also might be a good solution.
