#  [TEAMMATES](https://github.com/beatrizdstavares/teammates)


## Table of contents
1. [Introduction](#introduction)
2. [Candidate issues](#issues)
3. [Development Workflow](#workflow)
4. [High Level Architecture](#architecture)
4. [Chosen Issues](#chosenIssues)
  1. [Issue 1](#issue1)
  2. [Issue 2](#issue2)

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
