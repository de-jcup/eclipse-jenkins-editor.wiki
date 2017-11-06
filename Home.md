# Welcome to the Jenkins Editor Wiki!

![Jenkins Editor Logo](https://github.com/de-jcup/eclipse-jenkins-editor/raw/master/jenkins-editor-plugin/html/images/jenkins-editor-logo.png)

Is a eclipse plugin to edit jenkins files named as `Jenkinsfile` . See https://jenkins.io/doc/book/pipeline/jenkinsfile/ for more information about syntax etc.

## Installation by eclipse marketplace
The editor is currently in a BETA phase and is available at
https://marketplace.eclipse.org/content/jenkins-editor

## Features
- Syntax highlighting (customizable) + default colors for dark theme
- Outline + Quick outline (CTRL + o)
- Simple groovy script validation support
- Bracket switching (CTRL + p)
- Block commenting (CTRL + 7)
- [Validate by Jenkins Linter](https://github.com/de-jcup/eclipse-jenkins-editor/wiki/Validate-by-Jenkins-Linter)

## Screen shots
### White Theme screen shots
![White theme - editor + outline and quick outline](https://github.com/de-jcup/eclipse-jenkins-editor/raw/master/jenkins-editor-other/images/screenshot-white-theme-jenkinsfile-with-outline-and-quickoutline.png)
### Dark Theme screen shots
![Dark Theme - editor + outline](https://github.com/de-jcup/eclipse-jenkins-editor/raw/master/jenkins-editor-other/images/screenshot-dark-theme-jenkinsfile-with-outline.png)

## FAQs
### Why is a egradle main plugin installed /necessary ?
EGradle was refactored with 2.2.0 to provide Jenkins Editor with groovy capabilities EGradle already had. So the editor plugin itself is pretty small and uses many features from egradle main plugin.