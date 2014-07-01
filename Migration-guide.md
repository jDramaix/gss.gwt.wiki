The migration is straightforward: 
- Replace `com.google.gwt.resources.client.CssResource` by `com.google.gwt.resources.client.GssResource` in your project.
- Use the converter to migrate your CSS to a file compatible with GssResource.

# The converter
In order to facilitate the migration to GssResource, you can use the converter included in the gssresource.jar. The converter is runnable java class named `com.google.gwt.resources.converter.Css2Gss` that takes the path of the css file to convert in input and outputs the converted file on the stdout.

In order to run correctly, you need the gwt-user.jar, gwt-dev.jar, Google Guava, the last closure-stylesheet jar and the last gssresource jar in your classpath. See [installation guide](https://github.com/jDramaix/gss.gwt/wiki/Installation-Guide) to know the version to use and download them.

```bash
CONVERTER_CLASS_PATH="/path/to/gwt-user.jar:/path/to/gwt-dev.jar:/path/to/guava.jar:/path/to/closure-stylesheet.jar:/path/to/gssresource.jar"
java -cp $CONVERTER_CLASS_PATH com.google.gwt.resources.converter.Css2Gss /path/to/cssFileToconvert.css
```

## Notes
- The comments of your original files will be removed during the conversion. See issue #45
- The GSS compiler requires to use the comment `/* @alternate */` if you define several times the same property inside a css block (See https://code.google.com/p/closure-stylesheets/#Linting). The converter doesn't add this comment automatically and this is intentional in order that you check if these multiple definitions are needed or not. 

# Use the web app
If you have a little number of files to convert, you can use this following web application: http://css2gss.appspot.com/

Paste your css file content in the left textarea and press the 'convert' button. The result is displayed in 
the right textarea.

I hope you like the flat design of this application ;)

## Note
Sometimes ou could receive a popup alert with the text "Ooops something went wrong..". The cause is that we need to write a file on Google app engine blobstore and then read it in order to be able to convert it. Sometimes, the file is not available yet when we try to read it. If you push the convert button again, it should work as expected.