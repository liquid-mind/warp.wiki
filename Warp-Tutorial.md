# Warp Tutorial

## Purpose and Target Audience

The Warp persistent process engine allows for Java applications to seamlessly integrate with so-called slow agents—a slow agent is usually a human being, but can also be a high-latency automated system. It achieves this by allowing for special kinds of Java threads—aka persistent processes—that can easily synchronise with these agents and can be swapped into and out of main memory.

While this software is still experimental, most of the features targeted for a 1.0 release are now functional. In the interest of gathering feedback and shaping further development, we have put together this first glimpse. This tutorial is intended for Java developers, particularly those that have experience with enterprise technologies, such as JEE, BPEL, BPMN and UML, since the main application of Warp is to better support business processes in Java.

## Requirements

Warp has been tested on the following platform:

* Macbook Pro with Mac OS 10.9.3
* Java 1.7.0_21
* Apache Ant 1.9.3

Since Warp is written in Java, it may work on other platforms, however some of its internals perform low-level operations that may require further testing. The 1.0 release will of course support a wide range of platforms out of the box.

