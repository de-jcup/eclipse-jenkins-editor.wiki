# Jenkins CLI setup
## How can I setup my credentials?
Currently the editor does support only `anonymous `or login by `username + apiToken`.
### API-Token
To setup credentials for Jenkins CLI open the preference page and press the "Credentials..." button as shown in next picture. Setup user name and API-Token. The data will be stored secured by eclipse.

![Jenkins CLI Preferences for API-Token](https://github.com/de-jcup/eclipse-jenkins-editor/raw/master/jenkins-editor-other/images/screenshot-jenkins-linter-preferences.png)

#### Get your API-Token
To get your api token for your user open the URL:` JENKINS_URL/user/$userName/configure`

_As an example: `http://localhost:8080/user/albert/configure`_

#### Test connection
There exists a _Test connection_ button where you can check server connection works. When pressed a valid linter evaluation is triggered. If not possible an error will be shown, otherwise an information about success.

#### Self signed certificates / Problems with HTTPS
When you use `HTTPS `and your Jenkins got only a self signed certificate you will have problems with connection because your `JRE `does not trust the certificate.

If this happens you can (from Version 1.1.0) now **disable certifcate check** inside preferences too.
**But be careful with this option** - use it only when you have no other way to trust your own servers!