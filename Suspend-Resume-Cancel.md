Suspend/Resume/Cancel

In the early days of Java, the _java.lang.Thread_ class defined methods for suspending, resuming and stopping threads. These methods have since been deprecated (see [Why are Thread.stop, Thread.suspend and Thread.resume Deprecated?](http://docs.oracle.com/javase/7/docs/technotes/guides/concurrency/threadPrimitiveDeprecation.html) ). The issue is that these methods can cause a thread to release any monitors it may have acquired, thereby leaving the associated resources in an inconsistent state.

Saraswati’s approach is intrinsically different, as it does not allow for persistent processes to hold locks on monitors, but rather it uses a combination of messaging and transactions to synchronise processes and protect resources. Both mechanisms are intrinsically atomic, meaning that they are guaranteed to either execute completely or not at all. As a result, persistent processes do not suffer from the same consistency issues as Java threads and can therefore be safely suspended, resumed and cancelled.

To see this in action, go back to the _simpleListener_ and type in the following commands:

    cd /saraswati/examples/simpleListener
    ant deploy
    ant start-process

Now, go to the admin console and navigate to the process you just started. At the top right-hand corner of the screen you will see the four buttons _suspend process_, _resume process_, _cancel process_ and _destroy process_—click on _suspend process_. The process is now suspended, and if you examine the system log you will see that the process has entered the suspended state. Go back to the console and enter:

    ant send-event

The event will be sent to the process, however, since the process is suspended, it will not be able to receive it. Try refreshing the browser and confirm that the process is still in the suspended state. Then, click on the _resume process_ to allow the process to continue. In the system log, you should see that the process received the _resume_ event and thus exited the _suspended_ state. You may need to refresh the browser to see that the process has actually completed—this is because the browser update immediately following the _resume process_ may be too quick for the process to have completed.

While persistent processes do not need to worry about monitors, they do have to care about volatility, and as a result the suspend/resume/cancel may only be invoked on a process that is in the _stable_ state (actually, suspend/resume can be forced to work when the process is in the _volatile state_, but this is not the default behaviour).
