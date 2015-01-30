The lifecycle of a Java thread begins when an instance of _java.lang.Thread_ is created via the _new_ operator and ends when that instance is finally reclaimed by the garbage collector. By contrast, the lifecycle of a persistent process begins with the invocation of the _PProcessManager.create()_ method and ends with the invocation of the _PProcessHandle.destroy()_ method. Note that persistent processes employ in a _non-shared memory model_ and cannot therefore be instantiated directly by the _new_ operator. Because persistent processes, unlike Threads, are designed to survive the JVM that created them, they are not subject to garbage collection and must therefore be specifically “de-allocated” (i.e., deleted) when no longer needed.

A key difference between Java threads and persistent processes is that the latter’s results are stored as part of it’s internal state and are available for other threads and processes for the remainder of its lifecycle. This means that results may be evaluated asynchronously, possibly at a much later date and by completely different threads/processes than the one that created it. Imagine, for example, a workflow that manages the production of a document by a number of editors—the result would be the final draft of the document.

Process results may be either a return value or an exception as defined by the _java.util.concurrent.Callable.call()_ and _java.lang.Runnable.run()_ methods. Note, however, that _run()_ cannot return a value (though it can still throw runtime exceptions). As with Java threads, persistent process results are available through the _java.util.concurrent.Future_ interface. Unlike threads, however, futures for persistent processes are obtained directly from the processes themselves via the _PProcessHandle.getFuture()_ method.

The example in _lifecycleAndFutures_ shows how to define a _Callable_ to return a result and a _Future_ to retrieve it:

    cd /saraswati/examples/lifecycleAndFutures
    ant deploy
    ant run
