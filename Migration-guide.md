# The converter
In order to facilitate the migration to GssResource, you can use the converter included in the gssresource.jar. The converter is runnable java class named `com.google.gwt.resources.converter.Css2Gss` that takes the path of the css file to convert in input and outputs the converted file on the stdout.

In order to run correctly, you need the gwt-user.jar, gwt-dev.jar, Google Guava, the last closure-stylesheet jar and the last gssresource jar in your classpath. See [installation guide](https://github.com/jDramaix/gss.gwt/wiki/Installation-Guide) to know the version to use and download them.

```bash
CONVERTER_CLASS_PATH="/path/to/gwt-user.jar:/path/to/gwt-dev.jar:/path/to/guava.jar:/path/to/closure-stylesheet.jar:/path/to/gssresource.jar"
java -cp $CONVERTER_CLASS_PATH com.google.gwt.resources.converter.Css2Gss /path/to/cssFileToconvert.css
```

## Note
The comments of your original files will be removed during the conversion. See issue #45

