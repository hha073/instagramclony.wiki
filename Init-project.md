### Introduction
This part aims to show how we create project and add some necessary factors like application class, common libraries.

### Project Pattern
This project will follow MVP pattern to make project easy to read, maintain, test...
MVP : Model - View - Presenter.
If you are not familiar with this pattern, there're many article with clear explanation and useful tips for you to explore.

### Project Package Structure
I recommended building package structure by feature-oriented. Example we will put all View, Presenter, Model and any stuffs are involved with the feature.
_Login Function_
* Login Activity
* Login Presenter
* Login Presenter Implement
* Login Interactor
* Login Interactor Implement
* Login View
* and so on.

### Create Application Class
* Create Java class in root package, with name "App" or "MyApp" or whatever you want.
* Extend Application
* Create instance of its
* Override onCreate() and init "instance = this"
* Create two methods to get instance of App and get global application context.

`public static App getInstance() {
        if(instance == null) {
            instance = new App();
        }
        return instance;
    }`

`public static Context getAppContext() {
        return instance.getApplicationContext();
    }`

* Add "name" attribute of <Application> in AndroidManifest.xml

`android:name=".App"`

Everytime application starts, it will run into this class first.