# Why is a there a dependency to egradle ?
[EGradle](https://github.com/de-jcup/egradle) was refactored with [2.2.0](https://github.com/de-jcup/egradle/releases/tag/v2.2.0) to provide Jenkins Editor with groovy capabilities EGradle already had. So the editor plugin itself is pretty small and uses many features from egradle main plugin.

# Why is my scripted pipeline not visible in outline view?
Please look at https://github.com/de-jcup/eclipse-jenkins-editor/wiki/Outline#scripted-pipelines for details.

# I have the newest version but I do not have the feature described in wiki
This wiki site sometimes contains feature descriptions and screenshots currently under development and available at next release - so please dont't be confused when your update-to-date installation does not have all features explained.
For release information please look at https://github.com/de-jcup/eclipse-jenkins-editor/releases

# How can I open other files than `Jenkinsfile` with Jenkins Editor?
When you have for example a file called `JenkinsfileMerge` and you want to open this file by `Jenkins Editor` you just have to do following:
![image](https://user-images.githubusercontent.com/11644753/36278377-f41c67de-1293-11e8-8991-7823c08559b0.png)

![image](https://user-images.githubusercontent.com/11644753/36278559-7e8444b4-1294-11e8-9f95-591a56fbf895.png)

Just press OK and your file is opened with `Jenkins Editor` as wanted. If you like you can turn on the checkbox, so every file named `JenkinsfileMerge` will be opened in future with `Jenkins Editor` by default.

Another way is to associate the filenames in preferences:
![image](https://user-images.githubusercontent.com/11644753/36278689-da2ee72e-1294-11e8-885e-22996616be3f.png)
Just call `Add...` and do same as described before.