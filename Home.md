# _DRAFT_ 


## How do you go from an empty namespace, to your app deployed along with all supporting services?

![From Nothing to CI/CD](https://github.com/dkelsey/os-sample-python/wiki/images/From_Nothing_to_CI_CD.png)

# Baby Steps

----
Here I will outline a hypothetical journey of a team that starts from nothing, a team who is new to the Lab, new to OpenShift, DevOps etc.  Maybe the team doesn't yet understand what Jenkins is… or what Cloud Native Apps are.


### Things you will learn:

- How to get your app into OpenShift
- How to transform your running app, all its OpenShift objects and configurations and turn them into Templates.   These templates can be re-used to quickly, easily standup other completely independent versions of your app with small variation in configuration and version.
- Things that are available to you to orchestrate the provisioning of components of your app

----
# Onward

* [Starting Point: A Basic App](https://github.com/dkelsey/os-sample-python/wiki/Starting-Point:-Basic-App-Setup)
* [Transformation to Templates](https://github.com/dkelsey/os-sample-python/wiki/Transformation-to-Templates)
* [using the `bcdk`: A Jenkins Pipline that is `PR` triggered](https://github.com/dkelsey/os-sample-python/wiki/Using-the-bcdk--A-Jenkins-Pipeline-That-is-PR-Triggered)

----

I was asked to create a demonstration pipeline in OpenShift.<br>
[Create a demonstration App in OpenShift](https://github.com/bcdevops/platform-services/issues/119)

- [X] A basic application running in OpenShift - that works and can be poked at.
- [x] A basic working pipeline triggered by a push or pull request (PR) in GitHub.
- [ ] unit test or code scanning and deployment orchestrated by Jenkins
- [ ] documentation that walks through components, setup instructions, links to other documentation.

My intention here is for this document to walk the reader through the stages and
steps I went through to set this up.


* I'll start with the most basic setup of the app in OpenShift.
* Then transforming the setup to declarative artifacts
  - a build config and
  - a deployment config template.
* Then I'll describe creating a pipeline in OpenShift using the `bcdk`.
