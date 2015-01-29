In this example, we demonstrate what places Saraswati persistent processes apart from normal Java threads. The source files are located in saraswati/examples/simpleListener/src. The process defined in SimpleListenerRunnable.java looks like this:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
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
The key step here is the invocation of the listen() method in line 19—persistent processes communicate with each other and with the outside world by sending and receiving events through persistent event queues. Each persistent process has one default event queue.

When a process invokes the listen() method it enters the listening state, a sub-state of waiting (see state diagram above). Processes in the waiting state may be automatically swapped into and out of persistent storage by the process engine. This means, e.g., that our SimpleListenerRunnable may safely remain in the listening state for an extended period of time—indefinitely, in fact—without consuming scarce system resources such as memory and threads.

In SimpleListenerClient we see that there are two steps to executing the process. The first consists of creating and starting the process, while the second sends an event and waits for the process to complete. This simulates the use case in which a process must wait for a slow agent, such as a person, to complete an external task.

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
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
We will demonstrate the persistent capabilities by starting the process, shutting down the server, examining the process’s persistent state, restarting the server and then completing the process. To begin, enter the following commands:

cd /saraswati/examples/simpleListener
ant deploy
ant start-process
In your browser, you should now see the Simple Listener Process in the listening state:

Screen Shot 2014-05-26 at 08.43.22

Click on the process to go to the detail view. The system log shows that the process has been started and has entered the listening state. The stack trace shows that the process has stopped at line 28 in SimpleListenerRunnable.java.

Shutdown the server by clicking on the button at the top-right, then enter the following command:

ls /saraswati/pobjects
You should see a number of files with names such as:

PersistentEventQueueImpl-xxx
PersistentEventTopicImpl-xxx
PersistentProcessImpl-xxx
…
Where “xxx” is the UUID of the particular process/object. PersistentProcessImpl-xxx contains the entire process state for our Simple Listener Process process, including the call stack and program counter. In our case, this means that the state of execution within run() is frozen at the point at which listen() was called.

Restart the server by typing:

./saraswati
Then refresh your browser by clicking at the top-left on Saraswati Admin Console. Listing the files in /saraswati/pobjects reveals that PersistentProcessImpl-xxx has been removed from persistent storage and swapped back into main memory by the engine. From the point of view of the browser (as well as our client) nothing has changed.

Now complete the process by invoking:

ant send-event
Refresh the browser and notice that the process is now in the completed state and that the system log shows a number of state transitions following the listening state. In particular, notice the transitions to the passive state (Entered state: passive) and active state (Entered state: active): this marks where the process was swapped to persistent storage and back in again. Also notice that there is no more stack trace, since the process has now completed.