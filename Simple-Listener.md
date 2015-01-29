In this example, we demonstrate what places Saraswati persistent processes apart from normal Java threads. The source files are located in _saraswati/examples/simpleListener/src_. The process defined in _SimpleListenerRunnable.java_ looks like this:

```java
@PersistentClass
public class SimpleListenerRunnable implements Runnable, Serializable
{
    private static final long serialVersionUID = 1L;
    private static final Logger logger = PProcessStatic.getApplicationLogger( SimpleListenerRunnable.class.getName() );
     
    private String msg;
 
    public SimpleListenerRunnable( String msg )
    {
        super();
        this.msg = msg;
    }
 
    @Override
    public void run()
    {
        logger.info( "Before listening" );
        Event event = PProcessStatic.currentProcess().listen();
        logger.info( "After listening; msg=" + msg + event.getProperty( "My Property" ) );
    }
}
```

The key step here is the invocation of the _listen()_ method—persistent processes communicate with each other and with the outside world by sending and receiving events through _persistent event queues_. Each persistent process has one default event queue.

When a process invokes the _listen()_ method it enters the listening state, a sub-state of _waiting_ (see state diagram above). Processes in the _waiting_ state may be automatically swapped into and out of persistent storage by the process engine. This means, e.g., that our _SimpleListenerRunnable_ may safely remain in the listening state for an extended period of time—indefinitely, in fact—without consuming scarce system resources such as memory and threads.

In _SimpleListenerClient_ we see that there are two steps to executing the process. The first consists of creating and starting the process, while the second sends an event and waits for the process to complete. This simulates the use case in which a process must wait for a slow agent, such as a person, to complete an external task.

```java
public class SimpleListenerClient
{
    public static void main( String[] args ) throws IOException
    {
        PEnvironment env = PEnvironmentFactory.createRemote( "localhost", 1099 );
        PProcessManager pProcessManager = env.getPProcessManager();
         
        if ( args[ 0 ].equals( "startProcess" ) )
        {
            PProcessHandle handle = pProcessManager.create( new SimpleListenerRunnable( "hello" ), "My Process" );
            handle.start();
        }
        else
        {
            PProcessHandle handle = pProcessManager.findByName( "My Process" ).get( 0 );
            BasicEvent event = new BasicEvent();
            event.setProperty( "My Property", " world!" );
            handle.send( event );
            handle.join();
        }
    }
}
```

We will demonstrate the persistent capabilities by starting the process, shutting down the server, examining the process’s persistent state, restarting the server and then completing the process. To begin, enter the following commands:

    cd /saraswati/examples/simpleListener
    ant deploy
    ant start-process

In your browser, you should now see the _Simple Listener Process_ in the listening state:

[[images/Screen-Shot-2014-05-26-at-08.43.22-.png]]

Click on the process to go to the detail view. The system log shows that the process has been started and has entered the listening state. The stack trace shows that the process has stopped at line 28 in SimpleListenerRunnable.java.

Shutdown the server by clicking on the button at the top-right, then enter the following command:

    ls /saraswati/pobjects

You should see a number of files with names such as:

    PersistentEventQueueImpl-xxx
    PersistentEventTopicImpl-xxx
    PersistentProcessImpl-xxx
    ...

Where “xxx” is the UUID of the particular process/object. _PersistentProcessImpl-xxx_ contains the entire process state for our _Simple Listener Process_ process, including the call stack and program counter. In our case, this means that the state of execution within _run()_ is frozen at the point at which _listen()_ was called.

Restart the server by typing:

    ./saraswati

Then refresh your browser by clicking at the top-left on _Saraswati Admin Console_. Listing the files in _/saraswati/pobjects_ reveals that _PersistentProcessImpl-xxx_ has been removed from persistent storage and swapped back into main memory by the engine. From the point of view of the browser (as well as our client) nothing has changed.

Now complete the process by invoking:

    ant send-event

Refresh the browser and notice that the process is now in the _completed_ state and that the system log shows a number of state transitions following the _listening_ state. In particular, notice the transitions to the _passive_ state (Entered state: passive) and _active_ state (Entered state: active): this marks where the process was swapped to persistent storage and back in again. Also notice that there is no more stack trace, since the process has now completed.