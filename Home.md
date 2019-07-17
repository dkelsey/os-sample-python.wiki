# _DRAFT_ 

# The Pitch

You are a new team in the Lab.<br>
You've got an empty namespace.<br>
How do you go from an empty namespace, to your app deployed along with all supporting services?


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
