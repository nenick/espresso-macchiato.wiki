> Since Espresso Macchiato **0.1**

Basic view actions and assertions for a common view. Used as base class for mostly all view elements.
Extending this element is a good starting point if you need to create a new view element.

## Match view

### byId

> Since Espresso Macchiato **0.1**

Create new view element for given id.

### resource id constructor

> Since Espresso Macchiato **0.1**

Specify this element by his id.
### custom matcher constructor

> Since Espresso Macchiato **0.2**

Use this element with more specific matcher.

### findView(Matcher<View>... additionalMatcher)

## Element actions

### click

> Since Espresso Macchiato **0.1**

Perform a click on the view. Espresso can perform a click in many situations but this click is only successful if the view is displayed on screen. Click is also successful if the view is not clickable but without any effect.

See also

* [assertIsDisplayedOnScreen()](#assertIsDisplayedOnScreen)
* [Espresso View Action click()](http://developer.android.com/reference/android/support/test/espresso/action/ViewActions.html#click())

## Element Assertions

<a name="assertIsDisplayedOnScreen"></a>
### assertIsDisplayedOnScreen

> Since Espresso Macchiato **0.3**

Check that a view is currently full shown on the screen so the user can see it.
A view can exist and is in state visible but not currently displayed.

See also
* [assertIsVisible()](#assertIsVisible) To check if view is just visible.
* [Espresso isCompletelyDisplayed()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#isCompletelyDisplayed())

### assertIsVisible

> Since Espresso Macchiato **0.3**

Check that the view is in state visible.

See also

* [assertIsDisplayedOnScreen()](#assertIsDisplayedOnScreen) To check if the view is currently shown to the user.
* [Espresso View Matcher withEffectiveVisibility(Visibility visibility)](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#withEffectiveVisibility(android.support.test.espresso.matcher.ViewMatchers.Visibility))

### assertIsHidden

> Since Espresso Macchiato **0.3**

Check that the view is in state invisible or gone.

See also

* [Espresso View Matcher withEffectiveVisibility(Visibility visibility)](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#withEffectiveVisibility(android.support.test.espresso.matcher.ViewMatchers.Visibility))
### assertNotExist

> Since Espresso Macchiato **0.1**

Check that no view matches the given matcher in the view hierarchy.

See also

* [Espresso View Assertion doesNotExist()](http://developer.android.com/reference/android/support/test/espresso/assertion/ViewAssertions.html#doesNotExist())

### assertIsEnabled

> Since Espresso Macchiato **0.1**

Check that the view is in state enabled.

See also

* [Espresso View Matcher isEnabled()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#isEnabled())

### assertIsDisabled

> Since Espresso Macchiato **0.1**

Check that the view is in state disabled.

See also

* [Espresso View Matcher isEnabled()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#isEnabled())