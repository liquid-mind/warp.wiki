I want to stress again that this version of Saraswati is an experimental release and not intended for productive systems. The following limitations currently apply but will be addressed before final release:

**Error messages** &nbsp;&nbsp;&nbsp; In general, Saraswati does not provide meaningful error messages beyond what the (root) exceptions provide.

**Validation** &nbsp;&nbsp;&nbsp; There are a number of things that you must or must not do when defining persistent processes---such as declaring them serialisable or not using _synchronised_ block---however most of these constraints are not currently enforced. To the degree that they cause errors, those errors may be far removed from the actual cause.

**Language support** &nbsp;&nbsp;&nbsp; Only "normal" Java classes may be persistent, however inner classes and enums not supported. Also, generics are not supported at this time.

**Debugging support** &nbsp;&nbsp;&nbsp; While it is possible to set breakpoints for persistent processes, it is not possible to perform step over, step in or step out operations. As a workaround, some IDEs, such as eclipse, provide a way to run to the current line (e.g., CMD-R on Mac). To start Saraswati in debug mode, simply start with the "-debug" option and connect with a debugger on port 8000.

**Checkpoints** &nbsp;&nbsp;&nbsp; Persistent processes address reliability by allowing checkpoints to be set at certain critical points in their execution, e.g., immediately before invoking one of the _listen()_, _sleep()_ or _join()_ methods, however this feature is not yet implemented.

**Autodestroy and -checkpointing** &nbsp;&nbsp;&nbsp; Rather than manually destroying and/or checkpointing processes, developers may choose to ask the engine to perform these operations automatically according to some scheme. For example, for some use cases it might make sense to destroy processes as soon as they have completed executing, or to destroy processes some set period of time after completion. This feature, however, is not yet implemented.

**Memory management** &nbsp;&nbsp;&nbsp; While persistent processes are fully-functional and can survive, e.g.. a shutdown of the persistent process engine, there is currently no mechanism for actively evicting processes as resources become scarce. The final version will allow for configurable eviction strategies.