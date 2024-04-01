## `What is a process`
* The Android process is a Linux process.
* Whenever you want to launch a new application, Android creates a new process.
* The process will constitute the execution environment for the application's code.
* So basically it is a container in which the application executes.
* Process has a nice feature called `SAND-BOXING`, It states that the memory of a process can't be accessed by another process. Because of this other processes cannot interfere with the execution of your process.

## `Process Allocation Visualization`
![Untitled Diagram drawio](https://github.com/devrath/AndroidLifeCycleAlchemy/assets/1456191/0dfa6550-b512-4421-a74e-2d797d3631f3)
* See, When an Android device starts up, Several processes are created out of the box.
* In the diagram you can observe that some automatically created processes are `Location`, `Wifi`.
* Now when we start the application a new process is created for that app.

## `How to check the process that is running currently`
```kotlin
adb -e shell ps -A -o PID,NAME | grep -E "PID|istudio"
```
* We can observe that, Once the process is launched a new `process-id` is created and it remains active until the Android app is active.
* If we put the app in the background and bring it to the foreground later, We can observe that the `process-id` remains unchanged.
* If you kill the app and restart it again later, Then a new `process-id` will be allocated.



