> This document is currently under construction.

# Installation
Read the [installation guide](https://github.com/jDramaix/gss.gwt/wiki/Installation-Guide)

# Migration from CssResource
Read the [installation guide](https://github.com/jDramaix/gss.gwt/wiki/Installation-Guide)

# How to use it
Define a gss or css file

```css
/* Constants*/
@def MY_GRAY #555;
@def PADDING_RIGHT 50px;
@def PADDING_LEFT 50px;

/*mixin */
@defmixin size(WIDTH, HEIGHT) {
  width: WIDTH;
  height: HEIGHT;
}

@defmixin gradient(START_COLOR, END_COLOR) {
  background-color: START_COLOR; /* fallback color if gradients are not supported */
  /* @alternate */ background-image: -moz-linear-gradient(left, START_COLOR 0%, END_COLOR 100%);
  /* @alternate */ background-image: -webkit-linear-gradient(left, START_COLOR 0%, END_COLOR 100%);
  /* @alternate */ background-image: -o-linear-gradient(left, START_COLOR 0%, END_COLOR 100%);
  /* @alternate */ background-image: -ms-linear-gradient(left, START_COLOR 0%, END_COLOR 100%);
  background-image: linear-gradient(left, START_COLOR 0%, END_COLOR 100%);
}

/* CSS3 support */
@-moz-keyframes slidein {
    from {
        margin-left: 100%;
        width: 600px;
    }

    to {
        margin-left: 0%;
        width: 200px;
    }
}

@-webkit-keyframes slidein {
    from {
        margin-left: 100%;
        width: 600px;
    }

    to {
        margin-left: 0%;
        width: 200px;
    }
}

.animate {
    display: block;
    border: 1px solid black;
    border-radius: 5px;
    font-family:"Times New Roman",Georgia,Serif;
    width: 200px;
    -moz-animation-duration: 3s;
    -moz-animation-name: slidein;
    -webkit-animation-duration: 3s;
    -webkit-animation-name: slidein;
}

.class-name,  span[data-text^='styled'] {
    display: block;
    @mixin size(add(PADDING_RIGHT, 150px, PADDING_LEFT), 50px);
    padding-right: PADDING_RIGHT;
    margin-bottom:5px;
    color: MY_GRAY;
    @mixin gradient(#cc0000, #f07575);
}

```

Like with the `CssResource`, define an interface extending `com.google.gwt.resources.client.GssResource`. This interface will contains all method needed to access your css class name at runtime.

```java
public interface ApplicationStyle extends GssResource {

    String MY_GRAY();

    String PADDING_RIGHT();

    int PADDING_LEFT();

    @ClassName("class-name")
    String className2();

    String animate();
  }
```

and include it in a `ClientBundle`

```java
public interface ApplicationResources extends ClientBundle {
  @Source("application.gss")
  public ApplicationStyle style();
}
```

and you are now ready to use in your code :

```java
ApplicationResources applicationResources = GWT.create(ApplicationResources.class);
ApplicationStyle style = applicationResources.style();
style.ensureInjected();

// ...
Label l = new Label("My animated label");
l.addStyleName(style.animate());
```
## With UiBinder
`GssResource` extends `CssResource`, so you can use it in your UiBinder templates. In order to enable GssResource, you have to define the type of you `ui:style` as `com.google.gwt.resources.client.GssResource`

```xml
<ui:UiBinder xmlns:ui='urn:ui:com.google.gwt.uibinder'>

    <ui:style type="com.google.gwt.resources.client.GssResource">
        <!-- you can now use all the features of GssResource -->
        ...

    </ui:style>
```
# Features

## GSS features
GssResource support all the features offered by Closure stylesheet. Please refer to the [Closure stylesheet documentation](https://code.google.com/p/closure-stylesheets/#CSS_Extensions)

## GssResource features
In addition to the Closure stylesheet feature, GssResource supports also the majority of the features that was introduced in the famous CssResource.

### Constants
You can define constants using the `@def`at-rule. However GSS requires that the name of the constants are defined in upper-case.

```css
@def MY_CONSTANT 12px;
/* You can use function */
@def MARGIN mult(divide(100%, 6), 4);
```

### Runtime substitution
In order to provide runtime support for evaluating static methods when the stylesheet is injected, GssResource introduces the `eval()` method. This method can be used in your constant definitions or directly in your css rules.

```css
@def BLUE eval("com.foo.bar.client.resource.Colors.BLUE");

.red {
    color: eval("com.foo.bar.client.resource.Colors.RED");
}
```

### Value function
The value function can be used as before in CssResource: http://www.gwtproject.org/doc/latest/DevGuideClientBundle.html#Value_function

### Conditional CSS
GssResource provides `@if, `@elseif` and `@else` at-rules to create conditional CSS. These conditions often tests the value fo some deferred binding properties. In order to test these properties, GssResource provides an `is()`function. This function takes two parameters as arguments: the name of the property to test, the expected value and return false if the value of the property is different than the expected value, true otherwise. If you pass only one argument, the function supposed that you want to test the user agent.

```css
@if (is("ie8") || is("ie9") && !is("locale",  "en")) {
    .foo{
        padding: 8px;
    }
} 
@elseif (is("safari")) {
    .foo{
        padding: 18px;
    }
} 
@else {
    .foo{
        padding: 28px;
    }
}

```
Notes: 
- You can use conditional CSS in order to initialize a constant:
```CSS
@if (is("ie8") || is("ie9")) {
   @def PADDING 15px;
}
@else {
   @def PADDING 0;
}
```
- The `is()` function cannot be used outside of the conditional css context. `@def IS_IE8 is("ie8")` will not work.
- The Runtime evaluation in a static context is not supported anymore.
```CSS
/* This will not work */
@if (com.module.Foo.staticBooleanFunction()) {
  ... css rules ...
}
```
- You cannot use constants in your conditions.

### Image Sprites
You don't need to use a at-rule to define sprite in GssResource. You have to use the special `gwt-sprite` property. As before, this property will be replaced by the properties needed for building the sprite.

```CSS
.logout {
    gwt-sprite: "iconLogin";
    display: block;
    cursor: pointer;
}
```

### References to Data Resources
To get access to the url of your resource bundled in the same `ClientBundle`. GssResource introduces the `resourceUrl()` method. This function will generate a value `url('some_url')` based on the return value of `DataResource.getUrl()`. It can be used in your constant definitions or directly in your css rules.

```CSS
@def ALLER_REGULAR_TTF resourceUrl("allerRegularTtf");
@def ICON_PRINT_WHITE resourceUrl("iconPrintWhite");

.logout {
    background-image: resourceUrl("logout");
}
```

### RTL support
See https://code.google.com/p/closure-stylesheets/#RTL_Flipping

### External style classes
The `@external` at-rule can be used in `CssResource` to suppress selector obfuscation while still allowing programmatic access to the selector name. This at-rule can be still used with `GssResource` with some constraints:
- don't put a dot (`.`) in front of your style class
- if you use the `*` suffix, in order to match multiple style classes, you have to surround the expression with quotes.
```css
/* Don't obfuscate muLegacyClass and all classes starting with gwt- */
@external myLegacyClass 'gwt-*';
```

