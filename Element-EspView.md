> Since Espresso Macchiato **0.1**

Basic view actions and assertions for a common view. Used as base class for mostly all view elements.
Extending this element is a good starting point if you need to create a new view element.

* [Match View](#match-view)
* [Element Actions](#element-actions)
* [Element Assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspView.byId(int resourceId)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspView(int resourceId)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspView(Matcher<View> base)

> Since Espresso Macchiato **0.2**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))

### findView(Matcher<View>... additional)

> Since Espresso Macchiato **0.2**

Access the specified view by his initial base matcher. You can add additional matcher to specify the view by providing them as parameter. Method is protected to avoid to much unnecessary public methods.

<a name="element-actions" />
# Element actions

### click

> Since Espresso Macchiato **0.1**

Perform a click on the view. Espresso can perform a click in many situations but this click is only successful if the view is displayed on screen. Click is also successful if the view is not clickable but without any effect.

See also

* [assertIsDisplayedOnScreen()](#assertIsDisplayedOnScreen)
* [Espresso Action click()](http://developer.android.com/reference/android/support/test/espresso/action/ViewActions.html#click())

<a name="element-assertions" />
# Element Assertions

<a name="assertIsDisplayedOnScreen"></a>
### assertIsDisplayedOnScreen

> Since Espresso Macchiato **0.3**

Check that a view is currently full shown on the screen so the user can see it.
A view can exist and is in state visible but not currently displayed.

See also
* [assertIsVisible()](#assertIsVisible) To check if view is just visible.
* [Espresso Matcher isCompletelyDisplayed()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#isCompletelyDisplayed())

### assertIsVisible

> Since Espresso Macchiato **0.3**

Check that the view is in state visible.

See also

* [assertIsDisplayedOnScreen()](#assertIsDisplayedOnScreen) To check if the view is currently shown to the user.
* [Espresso Matcher withEffectiveVisibility(Visibility)](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#withEffectiveVisibility(android.support.test.espresso.matcher.ViewMatchers.Visibility))

### assertIsHidden

> Since Espresso Macchiato **0.3**

Check that the view is in state invisible or gone.

See also

* [Espresso Matcher withEffectiveVisibility(Visibility)](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#withEffectiveVisibility(android.support.test.espresso.matcher.ViewMatchers.Visibility))

### assertNotExist

> Since Espresso Macchiato **0.1**

Check that no view matches the given matcher in the view hierarchy.

See also

* [Espresso Assertion doesNotExist()](http://developer.android.com/reference/android/support/test/espresso/assertion/ViewAssertions.html#doesNotExist())

### assertIsEnabled

> Since Espresso Macchiato **0.1**

Check that the view is in state enabled.

See also

* [Espresso Matcher isEnabled()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#isEnabled())

### assertIsDisabled

> Since Espresso Macchiato **0.1**

Check that the view is in state disabled.

See also

* [Espresso Matcher isEnabled()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#isEnabled())