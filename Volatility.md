During execution, a persistent process may need to access a variety of resources, such as files, network connections and database transactions. Imagine what would happen if, say, we were to begin a database transaction immediately before invoking the _listen()_ method: since slow agents are by definition slow, there is a high likelihood that the transaction would no longer be valid by the time _listen()_ returns. To avoid this, Saraswati introduces the notion of _volatile resources_ and _process volatility_.

A volatile resource is one that can neither be persisted nor safely held for an extended period of time. The aforementioned examples fall into this category, but also less obvious “resources” such as non-persistent or non-serializable Java classes. To accommodate volatile resources, Saraswati introduces the special states _volatile_ or _stable_—at any given time, a process must be in exactly one of these states. Methods in persistent classes may use the _@PersistentMethod_ annotation to declare their volatility. To illustrate, let’s look at the persistent process defined in _/saraswati/examples/volatilityBasic_:

```java
@PersistentClass
public class VolatilityBasicRunnable implements Runnable, Serializable
{
    private static final long serialVersionUID = 1L;
    private static final Logger logger = PProcessStatic.getApplicationLogger( VolatilityBasicRunnable.class.getName() );
 
    private String fileName;
     
    public VolatilityBasicRunnable( String fileName )
    {
        super();
        this.fileName = fileName;
    }
 
    @Override
    @PersistentMethod( volatility=Volatility.STABLE )
    public void run()
    {
        logger.info( "Volatility=" + PProcessStatic.currentProcess().getVolatility() );
        accessVolatileResource();
    }
     
    @PersistentMethod( volatility=Volatility.VOLATILE )
    private void accessVolatileResource()
    {
        try
        {
            logger.info( "Volatility=" + PProcessStatic.currentProcess().getVolatility() );
            InputStream is = new FileInputStream( fileName );
            Reader r = new InputStreamReader( is );
            BufferedReader br = new BufferedReader( r );
            logger.info( br.readLine() );
            br.close();
        }
        catch ( IOException e )
        {
            logger.log( Level.SEVERE, "Caught exception", e );
        }
    }
}
```

Here, _accessVolatileResource()_ prints a line from a file and is thus declared a _volatile_ method. When _run()_ invokes _accessVolatileResource()_, the engine automatically sets the process’s volatility to _volatile_. The process remains in this state for the duration of the method, after which it reverts to whatever state was previously in effect (in this case, _stable_). As a result, the persistent process cannot be passivated as long as _accessVolatileResource()_ is executing.

You can try out the example with these commands:

    cd /saraswati/examples/volatilityBasic
    ant deploy
    ant run

# Transitions
When a persistent method invokes another persistent method, there are four possible transitions based on two possible volatilities per method:

| Invoking Method | Invoked Method | Status  |
|-----------------|----------------|---------|
| stable          | stable         | legal   |
| stable          | volatile       | legal   |
| volatile        | stable         | illegal |
| volatile        | volatile       | legal   |

All transitions are legal, except the transition from _volatile_ to _stable_ which results in a _VolatilityException_. The reason for this is that referencing _any_ volatile resource prevents the process from entering the _stable_ state, and since the invoking method might be holding such a reference, the engine must assume that it actually is and therefore throws the exception. This simple rule guarantees type safety in regards to process volatility.

The example located in _volatilityCases_ demonstrates the four possible transitions; you can try it with these commands:

    cd /saraswati/examples/volatilityCases
    ant deploy
    ant run

# Polymorphism

If a super class declares a method with a given volatility, a sub class may override that method, including its volatility. The rules governing combinations of overridden/overriding volatilities are analogous to the rules governing invoking/invoked methods:

| Overridden Method | Overriding Method | Status  |
|-------------------|-------------------|---------|
| stable            | stable            | legal   |
| stable            | volatile          | legal   |
| volatile          | stable            | illegal |
| volatile          | volatile          | legal   |

In contrast to the invocation rules, which are checked dynamically at runtime, the polymorphic rules are checked statically by the class loader. Any illegal volatility causes the class verifier to throw a _VolatilityException_ (note however that this feature is not yet supported; see Current Limitations).

It’s worth mentioning that the volatility of a method is the volatility of the method that is _actually_ invoked _after_ polymorphic resolution. Thus, given a super class c1 with a method m1 that is extended by a sub class c2 with an overriding method m2, invoking c1.m1 on an instance of c2 will result in the volatility being taken from c2.m2. By the same token, invoking super.m1 from any instance method of c2 will result in the volatility being taken from c1.m1.

The example located in _volatilityPolymorphic_ demonstrates these polymorphic principals. Use the following commands to run:

    cd /saraswati/examples/volatilityPolymorphic
    ant deploy
    ant run

# Dynamic Volatility

In addition to _stable_ and _volatile_, there are also _dynamic_ methods. The volatility of a dynamic method is defined as the volatility of the executing process at the moment of invocation. To understand why you might need a _dynamic_ method, consider these cases:

| Invoking Method | Invoked Method | Status                                                    |
|-----------------|----------------|-----------------------------------------------------------|
| stable          | stable         | legal                                                     |
| volatile        | stable         | illegal                                                   |
| stable          | volatile       | legal, but invoked method cannot invoke a stable method   |
| volatile        | volatile       | legal, but invoked method cannot invoke a stable method   |

Imagine a scenario in which the invoked method conditionally invokes either a stable or volatile method, based on some runtime criteria. For example, imagine an order processing workflow that automatically authorizes the order up to some predetermined limit, but then requires manual authorization. The problem is that there is no satisfactory way to determine the method volatility at compile-time: if declared _stable_, both _stable_ and _volatile_ methods may be invoked, but the method itself may not be invoked by a _volatile_ method. If declared _volatile_, the method may be invoked by both _stable_ and _volatile_ methods, but it is not allowed to invoke a _stable_ method. By declaring the method dynamic, the type checking is deferred to runtime:

| Invoking Method | Invoked Method (Compile Time) |
|-----------------|-------------------------------|
| stable          | dynamic --> stable            |
| volatile        | dynamic --> volatile          |

Of course, if a _volatile_ method invokes a _dynamic_ method that in turn invokes a _stable_ method, then a _VolatilityException_ will still occur. The point, however, is that the intermediate method can be more or less volatility agnostic. This may be desirable, e.g., when writing abstract base classes that need to define abstract methods that may be implemented as either _stable_ or _volatile_ methods.

The example in volatilityDynamic illustrates these ideas:

    cd /saraswati/examples/volatilityDynamic
    ant deploy
    ant run

# Initial Volatility

We have seen how a process’s volatility is determined by the volatility of the currently executing method and how _dynamic_ methods take on whatever volatility is in effect when they are invoked. But where does this all start? What is the first, or _initial_ volatility of a given process?

Persistent processes, like threads, begin with the _run()_ or _call()_ methods defined in the _Runnable_ or _Callable_ interfaces, respectively. If the initial _run()_/_call()_ method is declared either _stable_ or _volatile_, then the initial volatility is set accordingly. However, if the initial method is _dynamic_, then there is no way for the engine to know that method’s (runtime) volatility, since there is nothing that comes before it. This is where the rules for determining the initial volatility come into play:

| Condition                                                                                  | Rule                                               |
|--------------------------------------------------------------------------------------------|----------------------------------------------------|
| Initial method stable or volatile                                                          | Initial volatility determined by initial method    |
| Initial method dynamic and process created by other process                                | Initial volatility inherited from creating process |
| Initial method dynamic, process created by Java thread and no initial volatility specified | Initial volatility defaults to stable              |
| Initial method dynamic, process created by Java thread and initial volatility specified    | Initial volatility as specified                    |

The example in _volatilityInitial_ demonstrates these four cases:

    cd /saraswati/examples/volatilityInitial
    ant deploy
    ant run
