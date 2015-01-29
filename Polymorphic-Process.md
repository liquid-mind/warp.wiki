Polymorphic Process

In this example I’ll show how Warp can be used to improve the way high-level processes are designed. The source files are located in _warp/examples/polymorphicProcess/src_. This time, the process is defined as a class hierarchy beginning with _AbstractProcess_:

```java
@PersistentClass
public abstract class AbstractProcess implements Runnable, Serializable
{
    private static final long serialVersionUID = 1L;
     
    @Override
    public void run()
    {
        processStep1();
        processStep2();
        processStep3();
    }
     
    protected abstract void processStep1();
    protected abstract void processStep2();
    protected abstract void processStep3();
}
```

The process consists of the three abstract steps _processStep1()_, _processStep2()_ and _processStep3()_. _DefaultProcess_ provides fully-automated default implementations for these methods:

```java
@PersistentClass
public class DefaultProcess extends AbstractProcess
{
    private static final long serialVersionUID = 1L;
    private static final Logger logger = PProcessStatic.getApplicationLogger( DefaultProcess.class.getName() );
 
    @Override
    protected void processStep1()
    {
        logger.info( "DefaultProcess.processStep1()" );
    }
 
    @Override
    protected void processStep2()
    {
        logger.info( "DefaultProcess.processStep2()" );
    }
 
    @Override
    protected void processStep3()
    {
        logger.info( "DefaultProcess.processStep3()" );
    }
}
```

Now, imagine that we would like to define two discrete processes, one in which _processStep2()_ is fully-automated and one in which _processStep2()_ is performed by an external (slow) agent. We can achieve this by sub-classing _DefaultProcess_ into two separate classes with two separate implementations for _processStep2()_ as follows:

```java
@PersistentClass
public class FullyAutomatedProcess extends DefaultProcess
{
    private static final long serialVersionUID = 1L;
    private static final Logger logger = PProcessStatic.getApplicationLogger( FullyAutomatedProcess.class.getName() );
     
    @Override
    protected void processStep2()
    {
        logger.info( "FullyAutomatedProcess.processStep2()" );
    }
}

@PersistentClass
public class SemiAutomatedProcess extends DefaultProcess
{
    private static final long serialVersionUID = 1L;
    private static final Logger logger = PProcessStatic.getApplicationLogger( FullyAutomatedProcess.class.getName() );
     
    @Override
    protected void processStep2()
    {
        startExternalProcess();
        joinExternalProcess();
    }
     
    private void startExternalProcess()
    {
        logger.info( "SemiAutomatedProcess.startExternalProcess()" );
    }
     
    private void joinExternalProcess()
    {
        logger.info( "SemiAutomatedProcess.joinExternalProcess(): waiting for event..." );
        PProcessStatic.currentProcess().listen();
        logger.info( "SemiAutomatedProcess.joinExternalProcess(): ...event arrived" );
    }
}
```

In our example, _startExternalProcess()_ doesn’t actually do anything, but in a real-world example, this would be the place where you would, e.g., notify a user by email to take some action.

A key feature of the Warp persistent process engine is that it allows a process such as _AbstractProcess_ to not care about how its methods are implemented: it invokes _processStep2()_ as if it were a regular Java method, even though _processStep2()_‘s behaviour may be performed either by a machine or by a person. This would not be possible with a normal Java thread, or rather: it would not be feasible, since each waiting process would automatically lock the thread and all of its resources. In this way, Warp allows for _all_ behaviour—whether performed by _machines_ or by _people_, or some combination of the two—to be modelled as Java methods. And as a result, high-level, semi-automated processes, such as _AbstractProcess_ can be expressed as easily as low-level, fully-automated processes.

In addition to being always fully-automated or always semi-automated, processes may dynamically choose how to perform a task based on runtime data; for example:

```java
@PersistentClass
public class DynamicProcess extends DefaultProcess
{
    private static final long serialVersionUID = 1L;
    private static final Logger logger = PProcessStatic.getApplicationLogger( DynamicProcess.class.getName() );
     
    private DynamicType dynamicType;
 
    public DynamicProcess( DynamicType dynamicType )
    {
        super();
        this.dynamicType = dynamicType;
    }
 
    @Override
    protected void processStep2()
    {
        if ( dynamicType.equals( DynamicType.FULLY_AUTOMATED ) )
            processStep2FullyAutomated();
        else if ( dynamicType.equals( DynamicType.SEMI_AUTOMATED ) )
            processStep2SemiAutomated();
        else
            throw new IllegalStateException();
    }
     
    private void processStep2FullyAutomated()
    {
        logger.info( "DynamicProcess.processStep2FullyAutomated()" );
    }
     
    private void processStep2SemiAutomated()
    {
        startExternalProcess();
        joinExternalProcess();
    }
     
    private void startExternalProcess()
    {
        logger.info( "DynamicProcess.startExternalProcess()" );
    }
     
    private void joinExternalProcess()
    {
        logger.info( "DynamicProcess.joinExternalProcess(): waiting for event..." );
        PProcessStatic.currentProcess().listen();
        logger.info( "DynamicProcess.joinExternalProcess(): ...event arrived" );
    }
}
```

In this (somewhat contrived) example, the behaviour of the process is determined by the actual value of _dynamicType_ which may be either _FULLY_AUTOMATED_ or _SEMI_AUTOMATED_. Again, from the point of view of _AbstractProcess_, _processStep2_ looks the same in both cases.

The commands for running this example are:

    cd /warp/examples/polymorphicProcess
    ant deploy
    ant start-processes
    ant send-events