
[Guidelines](Contributing#guidelines)

[Testing](Contributing#testing)

[Deployment](Contributing#deployment)

[Documentation](Contributing#documentation)
_________________________

This wiki only holds information for people wishing to contribute to Odt commons library. For users, please refer to [the user docs template](https://github.com/opendatatrentino/odt-commons/blob/master/docs/README.md)

### Guidelines

**Avoiding boilerplate**: To avoid the indecent amount of boilerplate required by Java we generate immutable implementations from abstract classes using annotations of <a href="http://immutables.org" target="_blank"> immutables.org </a>, so we also follow its idioms. We usually configure _immutables_ by putting annotations
<a href="https://github.com/opendatatrentino/odt-commons/blob/master/src/main/java/eu/trentorise/opendata/commons/BuilderStyle.java" target="_blank"> @BuilderStyle </a> for big classes and <a href="https://github.com/opendatatrentino/odt-commons/blob/master/src/main/java/eu/trentorise/opendata/commons/SimpleStyle.java" target="_blank"> @SimpleStyle  </a> for small ones.

Notice that code generation should be done automatically by your IDE when you save the file above and only at compile time, there is no runtime dependency on _immutables.org_. So far we only tested NetBeans 8.0 and the only problem we found is that sometimes Netbeans forgets to notice generated classes have been updated. In this case a _Clean and Build_ solves the issue. When Netbeans is still so stubborn to not refresh classes, the last resort is modifying in some way the _pom.xml_, saving it and then reverting the change, this should do the trick.

**Name casing**: We follow Google's <a href="http://google-styleguide.googlecode.com/svn/trunk/javaguide.html#s5.3-camel-case" target="_blank">naming coding style</a>.

**Libraries**: When a feature is not satisfactorily covered by vanilla Java 6 we use <a href="https://github.com/google/guava" target="_blank"> Guava library </a>. Code must work in a Java 7 environment.

**Collections**: For collections we prefer <a href="https://code.google.com/p/guava-libraries/wiki/ImmutableCollectionsExplained" target="_blank"> Guava's immutable collections </a>

**Null values**: Null values are generally avoided and empty objects used instead. When no good empty object is found (for example for dates), we use null, marking type with JSR-305 @Nullable annotation (we considered using <a href="https://code.google.com/p/guava-libraries/wiki/UsingAndAvoidingNullExplained#Optional">Guava's Optional&lt;T&gt;</a> but is a bit verbose and might give issues with json serialization)

**Logging**: We use native Java logging (JUL), there's no need to have extra dependencies such as SLF4J.

### Testing

Tests are normal Junit tests which are run during the build. todo write how to enable logging during testing.

in the _dependencies_ section, add:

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
