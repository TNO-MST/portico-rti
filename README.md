![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/TNO-MST/portico-rti/build-publish-jar.yaml?branch=main&label=build&event=push)
[![Maven Central Version](https://img.shields.io/maven-central/v/nl.tno.org.portico/portico)](https://central.sonatype.com/artifact/nl.tno.org.portico/portico)

# Portico RTI

Portico is an open source HLA Run-Time Infrastructure (RTI) implementation and the main project is located on GitHub at [Portico](https://github.com/openlvc/portico).

The Portico RTI is distributed as source code and as executable code (JAR file), but not as a Maven artifact. 
Distributing code as a Maven artifact provides several advantages over simply sharing source code or compiled JAR files manually, such as dependency management and version control. This project provides the Maven artifacts for the Portico executable code.

# Use the Portico RTI in your application

Add the following dependency to your Maven POM:

```
<dependency>
	<groupId>nl.tno.org.portico</groupId>
	<artifactId>portico</artifactId>
	<version>2.1.3</version>
	<type>jar</type>
</dependency>
```

The version number of the Maven artifact reflects the version number of the Portico RTI.

No modifactions have been done on the Portico RTI executable and any issues with the Portico RTI should be reported in the upstream Portico project.

# Portico RTI Exception

If you’re trying to start an HLA federation with Portico over UDP multicast on Windows you may see the exception below. The exception indicates that the JVM is failing when JGroups (Portico’s networking layer) tries to set the network interface for multicast. This is a network configuration issue on your Windows machine rather than a Maven or Java compilation problem.

````
Caused by: java.net.SocketException: Invalid argument: setsockopt
	at java.base/sun.nio.ch.Net.setInterface6(Native Method)
	at java.base/sun.nio.ch.DatagramChannelImpl.setOption(DatagramChannelImpl.java:366)
	at java.base/sun.nio.ch.DatagramSocketAdaptor.setOption(DatagramSocketAdaptor.java:359)
	at java.base/sun.nio.ch.DatagramSocketAdaptor.setNetworkInterface(DatagramSocketAdaptor.java:531)
	at java.base/sun.nio.ch.DatagramSocketAdaptor.setInterface(DatagramSocketAdaptor.java:500)
	at java.base/java.net.MulticastSocket.setInterface(MulticastSocket.java:363)
	at org.jgroups.protocols.UDP.createSockets(UDP.java:385)
	at org.jgroups.protocols.UDP.start(UDP.java:225)
	at org.jgroups.stack.ProtocolStack.startStack(ProtocolStack.java:962)
	at org.jgroups.JChannel.startStack(JChannel.java:840)
	at org.jgroups.JChannel.connect(JChannel.java:278)
	at org.jgroups.JChannel.connect(JChannel.java:262)
	at org.portico.bindings.jgroups.channel.Channel.connect(Channel.java:129)
	... 14 more
````

This issue can be resolved by forcing the use of IPv4 for the JVM, using one  of the following:

````
set JAVA_OPTS=-Djava.net.preferIPv4Stack=true
````

or

````
mvn exec:exec -Dexec.vmArgs="-Djava.net.preferIPv4Stack=true"
````

Alternatively, when federates run on the same host, the JGroups Bind Address of the Portico RTI can be configured to a loopback address.
This can be accomplished via the `RTI.rid` file, or programmatically.

**Via RID file**

In the `RTI.rid` file set `portico.jgroups.udp.bindAddress` as follows:

````
portico.jgroups.udp.bindAddress = LOOPBACK
````

**Programmatically**

Set the system property `portico.jgroups.udp.bindAddress` to `LOOPBACK` in the application, before getting an RTI ambassador for the Portico RTI:

````
System.setProperty("portico.jgroups.udp.bindAddress", "LOOPBACK");
````

