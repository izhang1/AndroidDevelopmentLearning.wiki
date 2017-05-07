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

    * Starting a service
        * Intent intent = new Intent(this, HelloService.class);
        * startService(intent)
        *  
* Broadcast Receivers
    * Broadcast receivers respond to messages from other applications or from the system itself. These are known as intents or events. 
    * These are receivers that are going to respond to actions, such as when the system boots up or when the system receives a message. You can initialize receivers to start something when this happens. For example, when an SMS is received, you can create a notification to notify the user.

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

