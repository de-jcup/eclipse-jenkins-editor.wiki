Jenkins Editor supports TODO Tasks :
![Example picture for TODO task inside editor](https://user-images.githubusercontent.com/11644753/46346161-6b4d3600-c647-11e8-96c9-290dca3f5d49.png)  
_(for more details look into issue [37](https://github.com/de-jcup/eclipse-jenkins-editor/issues/37))_

There exists an own preference page were users can define the tasks, `TODO`and `FIXME`are the defaults.

![Example preference page screenshot](https://user-images.githubusercontent.com/11644753/46345957-b9ae0500-c646-11e8-8f6c-cbda23900ae1.png)

Eclipse will automatically detect those defined TODO tasks inside files named

* "Jenkinsfile"
* "*.jenkinsfile"
* "*.jenkins"

**Important:** If you open files being a "Jenkinsfile" but named in another way, the TODO task support will not handle those ones.