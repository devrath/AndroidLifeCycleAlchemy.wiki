## `What is an activity`
<img width="616" alt="Screenshot 2024-04-06 at 11 15 04 AM" src="https://github.com/devrath/AndroidLifeCycleAlchemy/assets/1456191/b4bdfc2b-6259-49c3-8f10-50b90bd06556">

* Consider an `android device` where you are viewing the screen.
* We launch an application, A process of that application is started.
* Then when we need to draw something `activity` is brought to the foreground.
* In the diagram you can see other applications are also present, So `SCREEN` becomes a shared resource. So there can be multiple applications competing for the shared screen resource.

## `Implications of screen being shared resource`
* The `OS` should be able to transfer the control from one activity to another.
* When this transfer happens, Both activities need to be notified about the transfer. Because the activity is in focus continuous drawing of the UI takes place and when the activity is out of focus the continuous drawing of the UI stops.
* Activities should be able to share the data between them.
* <--- Activity life cycle supports all these requirements --->

## `Activity as Context`
* `Activity` class extends `ContextWrapper` and this extends another class and so on. The `activity` has `10,000` lines of code so it is a hugely complex class.
* `Context` is an `abstract` class meaning it does not have an implementation and it is meant to be implemented by other classes such as `Activity`.
* So basically the `context` is the main interface between your source code and Android operating system.
* `Context` is a class that knows too much and does too much and what we call a `GOD-OBJECT`.
* Since our `activity` also extends `context`. The `activity` is also called a `GOD-OBJECT`.
* We should always prefer `COMPOSITION` over `INHERITANCE`, But as we can see here it is being ignored.

## `About back stack`
<img width="666" alt="Screenshot 2024-04-07 at 10 13 25 PM" src="https://github.com/devrath/AndroidLifeCycleAlchemy/assets/1456191/602b1a20-e0e1-427b-b4a8-a8f4c3210cd9">

