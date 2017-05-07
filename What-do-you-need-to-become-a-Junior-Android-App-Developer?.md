Welcome to the Android Development Learning wiki!

<strong> What is this for? </strong>
<p> This is going to be a general introduction for anyone who wants to do Android or want to get the necessary skills to become a Android developer. Specifically we are aiming for a Junior Android Developer, someone who has the base knowledge of Android and can make an impact immediately. This is also a response to a thread posted on reddit posing the question, <a href ="https://www.reddit.com/r/androiddev/comments/66obt0/what_are_the_thing_that_every_junior_android">What are the thing that every Junior Android Developer should know about?</a></p>

**Sections:**
1. Understand the Activity Lifecycle
2. Knowledge of the Main Components and what they are for
    * Activities
    * Services
    * Content Providers
    * Broadcast Receivers
3. Basic Knowledge of GIT
4. Design Patterns of Java 
    * Builders 
    * Factory
    * Singleton
5. Options for Persistent Data
    * Shared Prefs
    * DB
    * Files
6. Makes Simple Web Requests
    * Http
    * Deserialization 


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

**Main components of Android**
* Activities
    * Activities are considered one of the fundamental building blocks of Android apps. They server as the entry point for a user’s interaction with the app and helps navigate within the app and between apps. 
* Services
    * Application component that can perform long-running applications in the background, but does not provide a user interface. You can bind a component to a service to perform interprocess communications. Server can handle network transactions, play music or interact with a content provider. All from the background. 
    * 3 Types of Services
        * Scheduled - Service is scheduled with an API such as the JobScheduler. 
            * System schedules the jobs for execution at the appropriate time. 
        * Started 
            * A service that’s started after being called, calling the startService(). This runs int the background indefinitely, the service needs to stop on it’s own. 
        * Bound 
            * A service is bound when an application component binds to it by calling bindService(). This bound service offers client-server interface that allows components to interact with the service, send requests, receive results, and even do so across processes with interprocess communication. 
    * Basics
        * onStartCommand()
            * This method is invoked when calling the startService() command from an app component like an activity. 
            * This can run in the background indefinitely, therefore we need to implement stopSelf() or stopService. 
        * onBind()
            * This method is called when calling bindService(), when another component wants to bind with the service. Implementation of this method needs to include an interface that communicates with this service via IBinder. 
        * onCreate()
            * One time setup procedure before onBind() or onStartCommand()
        * onDestroy() 
            * This method is invoked when the service is no longer used. Should implement this to clean up any threads, listeners or receivers. 
    * XML 
        * The service needs to be declared in your application’s manifest file. 
        * <service android:name=“.ExampleService” /> 
        * https://developer.android.com/guide/topics/manifest/service-element.html
    * Intent Service
        * Subclass of Service that uses a worker thread to handle all of the start requests, one at a time. Best option if you don’t require your service to handle multiple requests simultaneously. 
        * public class HelloIntentService extends IntentService {


  
/**
   * A constructor is required, and must call the super 
IntentService(String)

   * constructor with a name for the worker thread.
   */

  
public HelloIntentService() {

      
super("HelloIntentService");

  
}


  
/**
   * The IntentService calls this method from the default worker thread with
   * the intent that started the service. When this method returns, IntentService
   * stops the service, as appropriate.
   */

  
@Override

  
protected void onHandleIntent(Intent intent) {

      
// Normally we would do some work here, like download a file.

      
// For our sample, we just sleep for 5 seconds.

      
try {

          
Thread.sleep(5000);

      
} catch (InterruptedException e) {

          
// Restore interrupt status.

          
Thread.currentThread().interrupt();

      
}

  
}
}
    * Starting a service
        * Intent intent = new Intent(this, HelloService.class);
        * startService(intent)
        *  
* Broadcast Receivers
    * Broadcast receivers respond to messages from other applications or from the system itself. These are known as intents or events. 
    * 
* Content Providers 
    * https://developer.android.com/guide/topics/providers/content-provider-basics.html
    * Access to a central repository of data. Content providers are primarily used by other applications, which accesses this provider using a provider client object. 
    * Content provider coordinates access to the data storage layers in your application for a number of different APIs and components.
        * Sharing access to your application data with another application
        * Sending data to a widget
        * Return custom search suggestions
        * Synchronizing application data with your server using AbstractThreadedSyncAdapter 
        * Loading data into UI using CursorLoader 
        * Query()
            * Content is stored similar to a SQL table and a query has similar attributes to doing a query in an SQL statement
            * 
        * Provider Data Type
            * Integer
            * Long Integer
            * Floating Point
            * Long Floating Point 

**Basic Knowledge of GIT**

**Design Patterns of Java**

**Options for Persistent Java**

**Makes Simple Web Requests**