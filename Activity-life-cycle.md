#### `LifecycleEvent` `->` `onCreate()`
* Android activities are instantiated by default.
* So anything you want to place in the constructor of a class, We place it in the `onCreate` event.
* This is the first method to be invoked when the new instance of the activity is instantiated.
* We need to call `setContentView()` to set the user interface to the activity.
* We need to call the `super` method call here else it will lead to a runtime exception.
* We should not start functional flows(Getting the data from the network).
* We should not allocate the resources here.

#### `LifecycleEvent` `->` `onDestroy()`
* This is invoked to let you know when the activity is not needed by you anymore.
* In Most of the scenarios the activity instance is destroyed after this method, But there are some scenarios where the activity instance remains active. 

#### `LifecycleEvent` `->` `onStart()`
* It is called when the activity gets control of any `visible area` of the screen.
* Here we register the observers that affect the user interface.
* Do update the user interface that tells the most updated state of the UI.
* Do start the functional flows that involve getting the data from the server or the database.
* Do not initialize the fields and properties.
* Don't start the animation.
* Don't access `mutex` shared resources. 

#### `LifecycleEvent` `->` `onStop()`
* It is called when the activity does not have control of any visible area of the screen.
* Unregistering the observables.
* `Pausing` or `Cancelling` functional flows.

#### `LifecycleEvent` `->` `onResume()`

#### `LifecycleEvent` `->` `onPause()`

