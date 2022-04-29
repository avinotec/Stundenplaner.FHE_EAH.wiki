The example feature is called "example".

### Remove a feature
`features.xml` in the EAH folder:
- change `true` to `false` in `<bool name="feature_example">true</bool>`

### Add a feature

`FeatureFragmentFactory.java`:
- add or comment out `case Features.FeatureId.EXAMPLE: fragment = ExampleFragment.newInstance(); break;`

`features.xml` in the EAH folder:
- add `<bool name="feature_example">true</bool>` or set it to `false`

`Features.java`:
- add `public static boolean EXAMPLE = false` in the class `Features`
- add `int EXAMPLE = n` to the class `FetaureId` and replace "n" with the next higher available id

`strings.xml` and `de\strings.xml`:
- set the string to display in the drawer by adding <string name="drawer_example" >Example/string>
- set the string for the english and german version of the app

`FeatureProvider.java`:
- add `case Features.FeatureId.EXAMPLE: stringRes = R.string.drawer_example; break;`