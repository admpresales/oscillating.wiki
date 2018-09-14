# Goal
## Fill out the analysis screen with multiple committers and Quality/Application Module coverage

**Steps you will need to perform to accomplish this task**
1. Assign the rest of the automated tests to the Quality Module
1. Set the committer's name, modify the dummyFile and commit the code.  **DO NOT PUSH IT**
1. Push the project and then run the pipeline
1. Explore what you have built

***
## 1. Assign the rest of the automated tests to the Quality Module
Go to the Unassigned tests and filter based on the pipeline "Corndog" and then assign all the tests to "Application Mobile Store->Mobile App".  You do not need to create a rule if you do not wish to.  It is your choice.

![3.1.10-octane-assign-quality-module.png](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/3.1.10-octane-assign-quality-module.png)

***
## 2. Set the committer's name, modify the dummyFile and commit the code.  &#x1F6D1;**DO NOT PUSH IT**
1. In this section, it will be repetitive but very easy if you follow the directions.  In your project, you will see a file under net.demo called "dummyFile".

![2.1.intellij-dummyFile.jpg](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/2.1.intellij-dummyFile.png)

The instructions are in the file.  Just be sure to open the IntelliJ terminal window to execute the "git config" commands similar to those below.
```
git config --global user.name "sally"
git config --global user.email "sally.smith@nga.net"
```

![2.2.intellij-terminal-window.jpg](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/2.2.intellij-terminal-window.png)

You can copy then paste between the dummyFile and the terminal window.
Delete the line that is noted in the dummyFile
Copy the defect and user story, Commit (&#x1F6D1;**DO NOT PUSH**)the code and paste the defect/user story in the Commit Message

2. Open the "UnstableTest" class and add the following comment anywhere you wish.

```
Prontopuffs are found at the Minnesota State Fair
```

Commit these changes and now Push the changes to the GitRepo in the devops container.

3. Run the Corndog pipleline.  You should now have a screen similar to this
![3.2.30-octane-pipeline.png](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/3.2.30-octane-pipeline.png)

4. Explore what you have built
1. Click on the number above the Commits to see all the commits, who made them, what are they related (stories/defects/source code/tests)
1. From the above page, look at the Application modules
1. From the page above, select "Failure analysis" and classify the failed build.
![3.2.40.octane-failed-build-classify.png](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/3.2.40.octane-failed-build-classify.png)

8. Take a look at how this changes the view by going back to the pipeline view
![3.2.50.octane-pipeline-classified.png](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/3.2.50.octane-pipeline-classified.png)

9. Go take a look at the stack trace of the alwaysThrowsExceptionPayPal and alwaysFailsPayPal tests.  Take a look a the LeanFT report when you are looking at the stack trace of the alwaysFailsPayPal test.

10. Go ahead say "I am on it"

![3.2.60.octane-failure-analysis-iamonit.png](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/3.2.60.octane-failure-analysis-iamonit.png)

11. Or say "Who's on it"

![3.2.80.octane-failure-analysis-whosonit.png](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/3.2.80.octane-failure-analysis-whosonit.png)

![3.2.70.octane-failure-analysis-whosonit.png](/AMSPreSales-Demos/Trainings/blob/master/images/2018-03-bootcamp/fillingin-octane-analysis/ex3/imgs/3.2.70.octane-failure-analysis-whosonit.png)

## [Continue](/AMSPreSales-Demos/Trainings/wiki/DevOps-Filling-In-Octane-Analysis-completion) &#x1f449;
