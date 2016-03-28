> Since Espresso Macchiato **X.X**

Checks and assertions for a .. initial short description and important notes ..

**This element inherited all actions and checks from [EspView](Element EspView).**

* [Match View](#match-view)
* [Element Actions](#element-actions)
* [Element Assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspXxx.byId(int)

> Since Espresso Macchiato **X.X**

Create element with base matcher for given id.

### EspXxx(int resourceId)

> Since Espresso Macchiato **X.X**

Create element with base matcher for given id.

### EspXxx(Matcher<View> base)

> Since Espresso Macchiato **X.X**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))

<a name="element-actions" />
# Element actions

For more actions see also [EspView](Element EspView#element-actions).

### action xxx

> Since Espresso Macchiato **X.X**

Perform ... description

See also

* [Espresso Action click()](http://developer.android.com/reference/android/support/test/espresso/action/ViewActions.html#click())

<a name="element-assertions" />
# Element Assertions

For more assertions see also [EspView](Element EspView#element-assertions).

### assert xxx

> Since Espresso Macchiato **X.X**

Check ... description

See also
* [Espresso Matcher isCompletelyDisplayed()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#withEffectiveVisibility(android.support.test.espresso.matcher.ViewMatchers.Visibility))