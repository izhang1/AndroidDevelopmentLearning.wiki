
**Understand the Activity Lifecycle**

onCreate()
* Activity enters the created state. This is where you need to implement the basic application startup logic. Binding data, initialize background threads and class-scope variables. Setup UI. 
* Param: savedInstanceState - Bundle object containing the activities previous state. 

onStart()
* Activity enters the started state. This call makes the activity visible to the user, prepares the activity to enter the foreground. This is where you would register broadcast receivers. 
* The onStart() state goes directly into the onResume() state. 

onResume()
* Activity enters the resumed state. The view comes into the foreground. Stays in this state until something happens to take focus away form the app. Ex) Notification, phone call, turning off device. 
* Interrupted events goes to a Paused state, which invokes the onPause() callback
* The Pause state can also come back to the resumed state, and you should initialize components released here. Ex) Camera init, mic init, GPS, ect. 

onPause()
* In the pause state the activity is expected to resume shortly. Still this activity should release system resources like broadcast receives, GPS, and other resources that activity does not need while paused. 
* Should not use this operation to save data, transactions or network calls. 
* In this call the app may be partly visible but have not completely stopped. This is the onStop() method. 

onStop()
* The activity has entered the stopped state. This means the activity is no longer visible to the user. Can happen if another activity takes over the whole screen or if the activity finished and is being terminated. 
* Unregister listeners and other important resources that might use better or leak memory. 
* Use the onStop() method to perform CPU-intensive shutdown operations. 

onRestart()
* The activity can be restarted, this calls the onStart() callback again and goes to the onResumed() state. If the activity is finished running, the system calls onDestroy(). 

onDestroy()
* This is called before the activity is destroyed. This is the final call that the activity receives. This can be automatically invoked by calling finish(). 

Activity State Saving
* If the activity begins to stop, the onSaveInstanceState() is called. This is where you would save the text in a EditText widget or the scroll position of a ListView widget. 
* Then you would probably want to restore it as well, which you can get by going to the savedInstanceState bundle. 
* onRestoreInstanceState() - This is called if there’s a saved state to restore, and doesn’t need to check the null value in the bundle. 

Fragment Lifecycle
*  This represents a portion of the user interface in an Android. You can resume fragments for multiple actives, combine multiple planes UI and modularity. 
* The lifecycle of a fragment is very similar to that of an activity. Fragments have to be part of an Android activity and the lifecycle is directly affected by the host activity’s lifecycle. This lives within the ViewGroup inside the activity’s view hierarchy, where the fragment can define it’s own layout. 
* Lifecycle
    * onAttach() -> onCreate() -> onCreateView() -> onActivityCreated() -> onStart() -> onResume() -> onPause() -> onStop() -> onDesctroyView() -> onDestroy() -> onDetach()
    * onAttach() 
        * Called when the fragment has been associated with the activity.
    * onCreateView()
        * This is where the fragment initializes the view. This is where you will need to return a view to the activity. 
    * onActivityCreated() 
        * Called when the activity’s onCreate() has returned
    * onDestroyView() 
        * Called when the view hierarchy associated with the fragment is being removed
    * onDetach() 
        * Called when the fragment is disassociated from the activity

