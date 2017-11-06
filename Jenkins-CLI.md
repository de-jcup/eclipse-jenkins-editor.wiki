# Jenkins CLI setup
## How can I setup my credentials?
Currently the editor does support only `anonymous `or login by `username + apiToken`.
### API-Token
To setup credentials for Jenkins CLI open the preference page and press the "Credentials..." button as shown in next picture. Setup user name and API-Token. The data will be stored secured by eclipse.

![Jenkins CLI Preferences for API-Token](https://github.com/de-jcup/eclipse-jenkins-editor/raw/master/jenkins-editor-other/images/screenshot-jenkins-linter-preferences.png)

#### Get your API-Token
To get your api token for your user open the URL:` JENKINS_URL/user/$userName/configure`

_As an example: `http://localhost:8080/user/albert/configure`_