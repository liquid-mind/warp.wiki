# Purpose and Target Audience

The Warp persistent process engine allows for Java applications to seamlessly integrate with so-called _slow agents_---a slow agent is usually a human being, but can also be a high-latency automated system. It achieves this by allowing for special kinds of Java threads---aka _persistent processes_---that can easily synchronise with these agents and can be swapped into and out of main memory.

While this software is still experimental, most of the features targeted for a 1.0 release are now functional. In the interest of gathering feedback and shaping further development, we have put together this first glimpse. This tutorial is intended for Java developers, particularly those that have experience with enterprise technologies, such as JEE, BPEL, BPMN and UML, since the main application of Warp is to better support business processes in Java.

# Requirements

Warp has been tested on the following platform:

* Macbook Pro with Mac OS 10.9.3
* Java 1.7.0_21
* Apache Ant 1.9.3

Since Warp is written in Java, it _may_ work on other platforms, however some of its internals perform low-level operations that may require further testing. The 1.0 release will of course support a wide range of platforms out of the box.

# Installation

You can download warp [here](https://github.com/liquid-mind/warp/releases/download/v1.0.0-alpha/warp-v1.0.0-alpha.tar.gz). Unpack the software with the following command:

    tar xzf warp-v1.0.0-alpha.tar.gz

You should see the following directory structure:

    warp
        /bin
        /conf
        /examples
        /lib

Switch to the _bin_ directory and start warp:

    cd warp/bin
    ./warp

You should see some output like this:

    2014-05-23 12:23:19.930:INFO:oejs.Server:main: jetty-9.1.2.v20140210
    2014-05-23 12:23:21.565:INFO:oejsh.ContextHandler:main: Started o.e.j.s.ServletContextHandler@3bffb31a{/,null,AVAILABLE}
    2014-05-23 12:23:21.575:INFO:oejs.ServerConnector:main: Started ServerConnector@605bd184{HTTP/1.1}{0.0.0.0:8080}

Make sure that TCP port 8080 on your local machine is free. Alternatively, you can change the port by editing the configuration file _warp/conf/warp-config.xml_.

Open a browser and point it to _localhost:8080_---you should see:

[[images/Screen-Shot-2014-05-23-at-13.59.11-.png]]

Initially, there will be no persistent processes to display. You can restart or stop the server by clicking either the _restart server_ or _shutdown server_ button in the top-right corner of the page.

# Examples

The following examples are located in _warp/examples_. Make sure that the server is running before invoking any of the ant targets.

* [Hello World!](Hello-World)
* [Simple Listener](Simple-Listener)
* [Polymorphic Process](Polymorphic-Process)
* [Volatility](Volatility)
* [Lifecycle and Futures](Lifecycle-And-Futures)
* [Suspend/Resume/Cancel](Suspend-Resume-Cancel)
* [Current Limitations](Current-Limitations)
