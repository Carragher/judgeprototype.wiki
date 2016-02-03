# Road Map  


## Step 1: February 22nd

  Step 1 will consist of the creation of a web app for the front end of the judging prototype. This front will simply create the basic interface that both the Judges, and the contestant will use. It will be developed in Ruby with the Rails framework.

  This step when completed should contain the web app interface. This interface should allow for integration with the Jenkins server at this stage, but Jenkins will not yet be implemented. This phase should also include the background database.

## Step 2: March 4th

  Step 2 will consist of the setting up of a Jenkins server, and basic configurations to it. With configurations the hope is to make is mesh with phase 1 in the phase.

  This step will simply be the setup of a Jenkins server. Minor configurations will be done so that it can interface with the web app.

## Step 3: Day of Contest

  Step 3 is the basic integration of the web app and the Jenkins server for compiling purposes. This step should provide a way for the web app to give code to the Jenkins server, and have the Jenkins server compile it and return it to the judges.

  This phase will be connecting the Web app to Jenkins. When this is complete this phase will also include actual testing with a mock contest to test the system to deal with any bugs or flaws in design. 


## Step 4: April 8th

  The goal of step four is to streamline the process created in the first three steps.

  This step is the fixing of any bugs that were found during any of the tests, that were not already dealt with in previous stages. This phase will include the addition of quality of life changes with the feedback from the users. This phase will also deal with some graphical improvements.

## Step 5: Continuous

  Step five is the improvement of features, as well as the addition of features that are not required for the prototype to run. Some ideas for these features are cloud based server, docker support, ETC.

  This phase will deal with the extension of existing features as well as the addition of non-vital features. If possible with time constraints I plan to have either VM support or Docker support by the end of the semester. This phase will deal with major features asked for by users if I choose to implement them.