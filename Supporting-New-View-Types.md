You can add support for new view types by adding new equivalent files to your project.  Here's a simple example for supporting [CircleImageView]()

In `your-project/src/main/equivalents`, add a file like this called `your-name-here.xib.yaml`:

```yaml
- id: de.hdodenhof.circleimageview.CircleImageView  # The name of the element in Android XML
  type: element  # This translates an element, rather than an attribute
  parent: ImageView  # Use the attribute translations from ImageView
  # Below is the element for an iOS XIB file:
  template: |
    <imageView clipsSubviews="YES" userInteractionEnabled="NO" contentMode="scaleAspectFill" horizontalHuggingPriority="251" verticalHuggingPriority="251" translatesAutoresizingMaskIntoConstraints="NO" >
      <userDefinedRuntimeAttributes>
        <userDefinedRuntimeAttribute type="boolean" keyPath="layer.masksToBounds" value="YES"/>
        <userDefinedRuntimeAttribute type="number" keyPath="layer.cornerRadius">
            <real key="value" value="~halfSize~"/>
        </userDefinedRuntimeAttribute>
      </userDefinedRuntimeAttributes>
    </imageView>
```

And a file like this called `your-name-here.html.yaml`:

```yaml
# Same format at the above, but for HTML instead
- id: com.adamstyrc.cookiecutter.CookieCutterImageView
  type: element
  template: '<div/>'
# Note that for HTML a class called `android-CookieCutterImageView` will be automatically added to the `div` for styling
```

When you translate your layouts the elements will appear as defined on the other side!

## Supporting attributes

If you want to support a new attribute or translate more complex things, check out the system's translation files for normal views in iOS and Web here:

- [layouts.xib.yaml](https://github.com/lightningkite/android-layout-translator/blob/master/android-runtime/src/main/equivalents/swift/layouts.xib.yaml)
- [layouts.html.yaml](https://github.com/lightningkite/android-layout-translator/blob/master/android-runtime/src/main/equivalents/ts/layouts.html.yaml)

There are very few things done with custom code - almost all of the translation details are implemented within these two files.  More documentation of the format will be added as requested.

## Supporting the views in code using Khrysalis

If you wish to use Khrysalis for code on your views, you can take a look on the Khrysalis Wiki for more information about code translations.