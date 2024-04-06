## `How to Achieve this`
* With the help of `ProcessLifecycleOwner` we can make sure that we can detect when the app goes to foreground and background.
* We can set up the observer in the `onCreate()` and the `observer` is triggered when the app transition takes place. 


## `Code`

**`Add the dependencies`**
```gradle
implementation "androidx.lifecycle:lifecycle-process:2.5.1"
``` 

**`Implementation in application class`**
```kotlin
class CustomApplication : Application() {
    
    override fun onCreate() {
        super.onCreate()
        ProcessLifecycleOwner.get().lifecycle.addObserver(MyAppLifecycleObserver())
    }
}

class MyAppLifecycleObserver: DefaultLifecycleObserver {

    override fun onStart(owner: LifecycleOwner) {
        super.onStart(owner)
        Timber.i("application is in foreground")
    }

    override fun onStop(owner: LifecycleOwner) {
        super.onStop(owner)
        Timber.i("application is in background")
    }
}
```