## `What is an activity`
<img width="616" alt="Screenshot 2024-04-06 at 11 15 04 AM" src="https://github.com/devrath/AndroidLifeCycleAlchemy/assets/1456191/b4bdfc2b-6259-49c3-8f10-50b90bd06556">

* Consider an `android device` where you are viewing the screen.
* We launch an application, A process of that application is started.
* Then when we need to draw something `activity` is brought to the foreground.
* In the diagram you can see other applications are also present, So `SCREEN` becomes a shared resource. So there can be multiple applications competing for the shared screen resource.

## `Implications of screen being shared resource`