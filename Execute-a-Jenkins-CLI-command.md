You can execute a Jenkins CLI command directly. For this case open JenkinsEditor console and press toolbar button as shown in next picture. With `help` you will fetch all possible commands allowed by server. 

If you want to start a command which needs user input you can use `${SOURCE}` as a parameter in dialog (location does not matter) to mark that the current source from editor shall be used as user input on server side. 

**But be aware:** If no Jenkins Editor is currently active the user input will always be an empty string!

![image](https://user-images.githubusercontent.com/11644753/64298526-26780080-cf76-11e9-99a9-1db3910f9861.png)
