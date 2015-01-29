# Hello world!

This example demonstrates how to create and start the simplest possible persistent process. The source files HelloWorldClient.java and HelloWorldRunnable.java are located under saraswati/examples/helloWorld/src. The process defined in HelloWorldRunnable.java looks like this:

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
@PersistentClass
public class HelloWorldRunnable implements Runnable, Serializable
{
    private static final long serialVersionUID = 1L;
    private static final Logger logger = PProcessStatic.getApplicationLogger( HelloWorldRunnable.class.getName() );
 
    @Override
    public void run()
    {
        logger.info( "hello world!" );
    }
}
Like Java threads, persistent processes must implement the Runnable or Callable interface. Also, since persistent processes may be swapped into and out of memory, they must be declared serializable. Finally, the @PersistentClass annotation tells the engine that this is a class whose methods may participate in persistent processes.

The client code located in HelloWorldClient.java looks like this:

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
public class HelloWorldClient
{
    public static void main( String[] args ) throws IOException
    {
        PEnvironment env = PEnvironmentFactory.createRemote( "localhost", 1099 );
        PProcessManager pProcessManager = env.getPProcessManager();
         
        PProcessHandle handle = pProcessManager.create( new HelloWorldRunnable() );
        handle.start();
        handle.join();
    }
}
Persistent processes are managed through the PProcessManager interface, which you obtain through an instance of PEnvironment. In this case, the persistent environment env is configured to point to the running server at localhost:1099 (note that the communication protocol is RMI). Once we have a manager, we create a process instance by invoking the create() method. We can then interact with and control the process through the PProcessHandle.

To execute this example, type the following commands:

cd /saraswati/examples/helloWorld
ant deploy
ant run
On the command line in which the server is running you should see something like this:

2014-05-23 12:42:30.521:INFO:oejs.ServerConnector:Thread-16: Stopped ServerConnector@53687596{HTTP/1.1}{0.0.0.0:8080}
2014-05-23 12:42:30.524:INFO:oejsh.ContextHandler:Thread-16: Stopped o.e.j.s.ServletContextHandler@10d1ae41{/,null,UNAVAILABLE}
2014-05-23 12:42:30.546:INFO:oejs.Server:Thread-16: jetty-9.1.2.v20140210
2014-05-23 12:42:30.547:INFO:oejsh.ContextHandler:Thread-16: Started o.e.j.s.ServletContextHandler@66b2a74d{/,null,AVAILABLE}
2014-05-23 12:42:30.548:INFO:oejs.ServerConnector:Thread-16: Started ServerConnector@5ff72860{HTTP/1.1}{0.0.0.0:8080}
In the admin console, you should now see a single process similar to this:

Screen Shot 2014-06-13 at 10.51.41

Click on the process to go to the detail page. Here you will see a number of key attributes, including its name, when it was created, what state it is currently in, etc. Note that every persistent process has a unique identifier represented by a 128-bit UUID. Click on the states (where it says completed, referencable, …) to go to the state machine overview. You should see an image like this:

Screen Shot 2014-05-23 at 13.52.01

Persistent processes share a number of states with Java threads—such as new, running, waiting—but because of their special capabilities, they also have some additional states. Those displayed in blue represent currently active states. Since some states are composite (i.e., nested) states, you may see more than one active state at any given time.

Click the back button on your browser to return to the detail view. Notice that there are two log files associated with the process. Click on the [+|-] symbol next to System Log to see an audit trail of events that took place within this process. Notice the output in Application Log produced by our HelloWorldRunnable class.