#### Dependency 'androidx.activity:activity:1.8.0' requires libraries
```
An issue was found when checking AAR metadata:  Dependency 'androidx.activity:activity:1.8.0' requires libraries and applications that depend on it to compile against version 34 or later of the  Android APIs.
```
**Solution:**
[_(Reference link)_](https://stackoverflow.com/questions/77271961/dependency-androidx-activityactivity1-8-0-requires-libraries-or-apps-that-de)
Replace this implemantation: implementation 'com.google.android.material:material:1.10.0' with: implementation 'com.google.android.material:material:1.8.0'