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
