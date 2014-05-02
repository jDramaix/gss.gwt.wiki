## Important note !
GssResource works only with GWT 2.6.

## Maven
There is not an official release yet, but you can start to use GssResource by using the latest snapshot :
just include this dependency in your pom.xml :
```xml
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
* [closure-stylesheet.jar](http://gwtquery-plugins.googlecode.com/svn/mavenrepo/com/google/closure-stylesheets/closure-stylesheets/v20140407/closure-stylesheets-v20140407.jar)
* [guava 12+](http://repo1.maven.org/maven2/com/google/guava/guava/17.0/guava-17.0.jar)