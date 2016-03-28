> Since Espresso Macchiato **0.1**

Checks and assertions for a Button.

**This element inherited all actions and checks from [EspView](Element EspView).**

* [Match View](#match-view)
* [Element Actions](#element-actions)
* [Element Assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspButton.byId(int)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspButton.byText(String)

> Since Espresso Macchiato **0.2**

Create element with base matcher for given text.

### EspButton(int resourceId)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspButton(Matcher<View> base)

> Since Espresso Macchiato **0.2**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))

<a name="element-actions" />
# Element actions

For more actions see also [EspView](Element EspView#element-actions).

<a name="element-assertions" />
# Element Assertions

For more assertions see also [EspView](Element EspView#element-assertions).

### assertTextIs(String expected)

> Since Espresso Macchiato **0.1**

Check that the element has the expected text.

See also
* [Espresso Matcher withText(String)](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#withText(java.lang.String))