## Important note !
GssResource works only with GWT 2.6.

## Maven
There is not an official release yet, but you can start to use GssResource by using the latest snapshot :
just include these blocks in your pom.xml :
```xml
  <repositories>
     <!-- ... -->
     <repository>
        <id>sonatype.snapshots</id>
        <name>Sonatype snapshot repository</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
        <snapshots>
           <enabled>true</enabled>
        </snapshots>
     </repository>
  </repositories>

  <dependencies>
     <!-- ... -->
     <dependency>
        <groupId>com.github.jdramaix</groupId>
        <artifactId>gssresource</artifactId>
        <version>1.0-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
  </dependencies>

```

## Manual installation
Download the following jar files and put them in your compilation classpath :
* [The latests snapshot of gssresource.jar](https://oss.sonatype.org/content/repositories/snapshots/com/github/jdramaix/gssresource/1.0-SNAPSHOT/)
* [closure-stylesheet.jar](http://gwtquery-plugins.googlecode.com/svn/mavenrepo/com/google/closure-stylesheets/closure-stylesheets/v20140530/closure-stylesheets-v20140530.jar)
* [guava 12+](http://repo1.maven.org/maven2/com/google/guava/guava/17.0/guava-17.0.jar)

## Inherits the module configuration
The last step consists to inherit the module configuration of the library in your module configuration file.

In your gwt.xml file add the following line:

```xml
<inherits name="com.google.gwt.resources.GssResource"/>
```