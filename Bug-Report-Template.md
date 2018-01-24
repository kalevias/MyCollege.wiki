The following is the bug report template you can use when submitting bug reports to GitHub. Note that anything in parentheses indicates what you should put there instead (as parentheses are used as comments in the below form).

When creating a bug report, please also remember to assign it to the person most likely to be able to tackle the issue. If you don't know who it should be assigned to, simply assign it to @jnick1, and he will properly assign the work from there. Please also remember to add the proper labels to the bug report, and which release is affected by the bug (milestone).

Finally, remember to include the, "Bug Report," header when you copy and paste the template into a bug report.

## Bug severity definitions
![](http://www.moofreechocolates.com/favicon.ico)**Bug-Blocker**  
The bug prevents users from being able to use a function of the application or causes data loss and no workaround is available. Examples: complete feature failure, fatal crashes with 100% reproducability, data loss on accessing database

![](https://www.sott.net/images/icons/up.png)**Bug-Critical**  
The bug prevents users from being able to use a function of the application or causes data loss, but a workaround exists. Examples: if a feature itself doesn't work, but can be accomplished by doing 10 complicated steps in another part of the application

![](https://i.imgur.com/h6TICRN.gif)**Bug-Major**  
The bug does not prevent users from being able to use a function of the application, but productivity is severely negatively affected. Examples: very poor loading times, unnecessarily complicated UI to the point of frustration

![](https://i.imgur.com/9GMXhEi.gif)**Bug-Minor**  
The bug does not prevent users from being able to use a function of the application, but user experience is negatively impacted. Examples: requiring user re-login to update changes made to a profile, no input validation feedback on forms

![](https://i.imgur.com/89J5EYv.gif)**Bug-Trivial**  
The bug has no impact on function of the application and only represents aesthetic improvements, typos, or the like. Examples: Minor optimizations in runtime, spelling errors, visual UI glitches

## Bug Report
**Security related:** (Yes|No)  
(Does the reported bug present a security issue?)  
**Attempted reproductions:** # (@who tested this?)  
(this should be at least 3 before you submit the report)  
(If you aren't the one who submitted the bug report, but you attempt to reproduce another bug, you can add yourself to the above list of testers, and increment the _attempted_ count by 1)  
**Successful reproductions:** #  
**Reproducabilty:** (Successful reproductions divided by Attempted reproductions)  
**Steps to reproduce**  
(List, in order, the exact steps required to reproduce this bug)

1. Step 1
1. Step 2
1. ...
1. Observe - (bug result)

**Expected results**  
(What did you expect the software to do, or what should the software do?)

**Actual results**  
(What did the software actually do?)

**Workaround**  
(If possible, how can users encountering the issue deal with the missing functionality, if applicable)

**Environment**  
(What web browser were you using, and at what exact time did you perform the tests to confirm the bug?)