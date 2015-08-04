
[Guidelines](Contributing#guidelines)

[Testing](Contributing#testing)

[Deployment](Contributing#deployment)

[Documentation](Contributing#documentation)
_________________________

This wiki only holds information for people wishing to contribute to Odt commons library. For users, please refer to [the user docs template](https://github.com/opendatatrentino/odt-commons/blob/master/docs/README.md)

### Guidelines

##### Avoiding boilerplate
To avoid the indecent amount of boilerplate required by Java we generate immutable implementations from abstract classes using annotations of <a href="http://immutables.org" target="_blank"> immutables.org </a>, so we also follow its idioms. We usually configure _immutables_ by putting annotations
<a href="https://github.com/opendatatrentino/odt-commons/blob/master/src/main/java/eu/trentorise/opendata/commons/BuilderStyle.java" target="_blank"> @BuilderStyle </a> for big classes and <a href="https://github.com/opendatatrentino/odt-commons/blob/master/src/main/java/eu/trentorise/opendata/commons/SimpleStyle.java" target="_blank"> @SimpleStyle  </a> for small ones.

Notice that code generation should be done automatically by your IDE when you save the file above and only at compile time, there is no runtime dependency on _immutables.org_. So far we only tested NetBeans 8.0 and the only problem we found is that sometimes Netbeans forgets to notice generated classes have been updated. In this case a _Clean and Build_ solves the issue. When Netbeans is still so stubborn to not refresh classes, the last resort is modifying in some way the _pom.xml_, saving it and then reverting the change, this should do the trick.

##### Name casing
We follow Google's <a href="http://google-styleguide.googlecode.com/svn/trunk/javaguide.html#s5.3-camel-case" target="_blank">naming coding style</a>.

##### Libraries
When a feature is not satisfactorily covered by vanilla Java 7 we use <a href="https://github.com/google/guava" target="_blank"> Guava library </a>. Code must work in a Java 7 environment.

##### Collections
For collections we prefer <a href="https://code.google.com/p/guava-libraries/wiki/ImmutableCollectionsExplained" target="_blank"> Guava's immutable collections </a>

##### Null values
Null values are generally avoided and empty objects used instead. When no good empty object is found (for example for dates), we use `null`, marking type with JSR-305 `@Nullable` annotation (we considered using <a href="https://code.google.com/p/guava-libraries/wiki/UsingAndAvoidingNullExplained#Optional">Guava's Optional&lt;T&gt;</a> but is a bit verbose and might give issues with json serialization)

##### Logging
We use native Java logging (JUL), there's no need to have extra dependencies such as SLF4J.

##### Internationalization

 <a href="http://icu-project.org/apiref/icu4j/com/ibm/icu/text/MessageFormat.html" target="_blank">
ICU4J MessageFormat</a> is adopted for localized string templates (although there is no dependency on ICU4J package).
 In Javascript you can use <a href="https://github.com/SlexAxton/messageformat.js/" target="_blank">MessageFormat.js</a> instead.

<a href="https://code.google.com/p/gettext-commons/" target="_blank">Gettext Java</a> is suggested.

todo actually Java Unified Expression language used by Validation api may also be a good option... todo write more.

##### Dates and time

We would like to have

* represent points in time, intervals, durations, and partial dates
* immutable objects
* store the original date as string if it is expressed in natural language and cannot be converted to machine readable format

Generally speaking in Java there are 4 ways to handle time:

**Date and Calendar**: These classes are deprecated and not immutable. They also don't handle partial dates. Date is always UTC (number of milliseconds since the Unix epoch, which occurred at midnight January 1st 1970, UTC.) while Calendar can store the timezone. Careful with `Date.toString()`, which will use local timezone. More to read <a href="http://stackoverflow.com/questions/308683/how-can-i-get-the-current-date-and-time-in-utc-or-gmt-in-java" target="_blank"> on stack overflow </a>.

**String**: Using <a href="https://en.wikipedia.org/wiki/ISO_8601" target="_blank">ISO 8061 </a> encoding it's possible to define points in time, partial dates, intervals and durations. It's obviously easy to serialize and immutable. In case original date is in natural language and cannot be parsed, there is also the option to store it as it is. Maybe we could prepend a character like 'NL' to make sure it will be considered invalid ISO 8601. todo how to manage it in Javascript? we need complete ISO 8601 spec support.

**Joda**: de facto standard library. Has immutable objects which are quite big and might bring problems on its own when serializing.

**ThreeTen**: Java 8 new library for time, made by the same author of Joda. There is also an Extras (as of July 2015 not yet at 1.0) library with things like Interval. ThreeTen and Extras  has a backport to Java 6 and 7, but currently some Extras (like Interval) are not backported.

For reasons of simplicity in APIs we use String. To do time manipulations, currently Joda looks like the most stable option. Maybe in the future we can switch to ThreeTen.

todo write more - What about formatting?

##### Exceptions

We don't use checked exceptions (the ones inheriting from `Exception`) and prefer runtime exceptions (that inherit from `RuntimeException`), so users can avoid try-catch boilerplate. Thrown exception _MUST_ be properly documented.

### Testing

Tests are normal Junit tests which are run during the build. todo write how to enable logging during testing.

in the `dependencies` section, add:

```xml
    <dependency>
      <groupId>eu.trentorise.opendata.commons</groupId>
      <artifactId>odt-commons</artifactId>
      <version>X.Y.Z-SNAPSHOT</version>
    </dependency>
```
where _X.Y.Z_ is the current version


### Deployment

To enable deployment, please see [odt-super-pom deploy prerequisites](https://github.com/opendatatrentino/odt-super-pom#deploy-prerequisites)

### Snapshot deployment

Snapshot deployment is done on Sonatype:
<a href="https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/commons/" target="_blank">https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/commons/</a>

with this command:

```
    mvn clean deploy
```

In Netbeans, you can also:

```
right click on the project -> Custom -> Deploy to Sonatype
```

### Documentation

For documentation we use the program <a href="https://github.com/opendatatrentino/josman" target="_blank">Josman</a> and follow its guidelines
