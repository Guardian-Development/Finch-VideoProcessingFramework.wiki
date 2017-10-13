![alt text](http://www.learntek.org/wp-content/uploads/2017/08/jenkins_image.png) 

Jenkins is a powerful Continuous Integration tool that can be used to automate the building and running of your projects tests. I have used Docker, a containerisation tool, that allows you to build essentially a small virtual machine to run your specified Jenkins configuration within. This has allowed me to specify my Jenkins configuration in code and allows me to deploy a new Jenkins instance with ease if for any reason my current instance breaks or becomes faulty. 

The code for my configuration lives in the 'ci' folder of my project. It uses common plugins to allow the building of Scala based projects, and uses Jenkins pipeline functionality to run builds for all branches of the code base. 

The main pain points getting to this configuration were to do with the configuration of the sbt plugin (which builds Scala projects) being automated into the build pipeline. After time spent getting the correct plugins installed I then ran into the problem of needing to specify my configuration through a Jenkinsfile (a special file used to tell Jenkins how to run your projects), whereas I previously configured this in the UI then saved the configuration file as part of the image.

Now I am at the point of using Jenkins with Docker I am really pleased with the configuration and am ready to move forwards with my project.