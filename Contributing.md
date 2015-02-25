
[Guidelines](Contributing#guidelines)

[Testing](Contributing#testing)

[Deployment](Contributing#deployment)

[Documentation](Contributing#documentation)
_________________________


### Guidelines

**Avoiding boilerplate**: To avoid the indecent amount of boilerplate required by Java we generate immutable implementations from abstract classes using annotations of <a href="http://immutables.org" target="_blank"> immutables.org </a>, so we also follow its idioms. We usually configure _immutables_ by putting annotations 
<a href="https://github.com/opendatatrentino/odt-commons/blob/master/src/main/java/eu/trentorise/opendata/commons/BuilderStyle.java" target="_blank"> @BuilderStyle </a> for big classes and <a href="https://github.com/opendatatrentino/odt-commons/blob/master/src/main/java/eu/trentorise/opendata/commons/SimpleStyle.java" target="_blank"> @SimpleStyle  </a> for small ones.

Notice that code generation should be done automatically by your IDE when you save the file above and only at compile time, there is no runtime dependency on _immutables.org_. So far we only tested NetBeans 8.0 and the only problem we found is that sometimes Netbeans forgets to notice generated classes have been updated. In this case a _Clean and Build_ solves the issue. When Netbeans is still so stubborn to not refresh classes, the last resort is modifying in some way the _pom.xml_, saving it and then reverting the change, this should do the trick.

**Name casing**: We follow Google's <a href="http://google-styleguide.googlecode.com/svn/trunk/javaguide.html#s5.3-camel-case" target="_blank">naming coding style</a>. 

**Libraries**: When a feature is not satisfactorily covered by vanilla Java 6 we use <a href="https://github.com/google/guava" target="_blank"> Guava library </a>. Code must work in a Java 6 environment.

**Collections**: For collections we prefer <a href="https://code.google.com/p/guava-libraries/wiki/ImmutableCollectionsExplained" target="_blank"> Guava's immutable collections </a>

**Null values**: Null values are generally avoided and empty objects used instead. When no good empty object is found (for example for dates), we use  <a href="https://code.google.com/p/guava-libraries/wiki/UsingAndAvoidingNullExplained#Optional">Guava's Optional&lt;T&gt;</a> The few fields that can be null are marked with JSR-305 @Nullable annotation. 

**Logging**: We use native Java logging (JUL), there's no need to have extra dependencies such as SLF4J. 

### Testing

Tests are normal Junit tests which are run during the build. todo write how to enable logging during testing.

#### Snapshot testing

WARNING: SNAPSHOTS ARE DEVELOPMENT VERSION THAT CAN CHANGE AT ANY TIME, DO NOT USE IT IN PRODUCTION

Snapshots are deployed to sonatype repositories. To use snapshots them in Maven, add this to your pom.xml:

```
  <repositories>
    <repository>
        <id>sonatype-nexus-snapshots</id>
        <name>project</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>            
    </repository>        
</repositories>
```

in the _dependencies_ section, add:

```        
    <dependency>
      <groupId>eu.trentorise.opendata.commons</groupId>
      <artifactId>odt-commons</artifactId>
      <version>X.Y.Z-SNAPSHOT</version>
    </dependency>
```
where _X.Y.Z_ is the current version


### Deployment  

#### Snapshot deployment 

Snapshot deployment is done on Sonatype: 
<a href="https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/commons/" target="_blank">https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/commons/</a>

```
    mvn clean deploy
```

#### Releasing

So far we only tried releasing from a Windows environment. Since Windows, Maven and Git don't play well together, we resorted to this hacky commands sequence:

```
mvn -DpushChanges=false release:clean release:prepare -Darguments=-Dgpg.passphrase=YOUR_GPG_PASSPHRASE

git push origin master

git push origin odt-commons-X.Y.Z

mvn release:perform -Darguments=-Dgpg.passphrase=YOUR_GPG_PASSPHRASE -Dmaven.wagon.http.ssl.allowall=true
```

where _X.Y.Z_ is the version you are trying to publish and _YOUR_GPG_PASSPHRASE_ is... your gpg passphrase

### Documentation

#### Desiderata: 
* Along with each release there should be a publication of the current wiki snapshot to the corresponding Github pages project repository, without the 'Contributing' stuff and with links to code on github pointing to correct commit. 

#### Problems:
* Github wikis are clunky, they are certainly ill suited for long technical documents. And we will have many to publish, along many repositories. 
* markdown to html conversion may be not so easy. 

#### Possible HTML5 only solutions:

##### <a href="http://www.w3.org/respec/"> ReSpec </a> 
* it's the system also used for W3C specs
* lightweight 
* practically browser only
* should automatically  generate TOC

##### <a href="https://github.com/oreillymedia/HTMLBook">HTMLBook</a> 
* specs endorsed by O'Reilly to produce digital books
* young
* still no tool to generate TOC