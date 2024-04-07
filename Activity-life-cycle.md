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


#### `LifecycleEvent` `->` `onStop()`