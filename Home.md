[Introduction](Home#introduction)

[Usage](Home#usage)

___________________________

### Introduction

Odt Commons is a Java library to hold utility classes shared in many OpenData in Trentino projects.
Inside you can find methods to handle logging, exception handling, immutability, build information.

### Usage

todo put maven 

In case updates are available, version numbers follow [semantic versioning](http://semver.org/) rules.

#### The API

Most objects in odt-commons are immutable, and make heavy use of <a href="https://code.google.com/p/guava-libraries/wiki/ImmutableCollectionsExplained" target="_blank"> Guava immutable collections </a>. In odt-commons, wherever you see a class called 'AbstractSomething', there will always be an immutable class 'Something' implementing it. 

##### Building objects

Immutable classes don't have public constructors, they only have  factory methods called _of()_. 

Todo put examples.


##### Logging

odt-commons uses native Java logging system (JUL). If you have an application which uses SLF4J logging system and want to see TraceProv logs, you can route logging with <a href="http://mvnrepository.com/artifact/org.slf4j/jul-to-slf4j" target="_blank">JUL to SLF4J bridge</a>, just remember <a href="http://stackoverflow.com/questions/9117030/jul-to-slf4j-bridge" target="_blank"> to programmatically install it first. </a>


