> Since Espresso Macchiato **0.1**

Checks and assertions for a EditText.

**This element inherited all actions and checks from [EspView](Element EspView).**

* [Match view](#match-view)
* [Element actions](#element-actions)
* [Element assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspEditText.byId(int)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspEditText.byText(String)

> Since Espresso Macchiato **0.2**

Create element with base matcher for given text.

### EspEditText(int resourceId)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspEditText(Matcher<View> base)

> Since Espresso Macchiato **0.2**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))

<a name="element-actions" />
# Element actions

For more actions see also [EspView](Element EspView#element-actions).

### replaceText(String newText)

> Since Espresso Macchiato **0.1**

Set newText to the element. Existing text is full replaced by this action.

See also

* [Espresso Action replaceText(String)](http://developer.android.com/reference/android/support/test/espresso/action/ViewActions.html#replaceText(java.lang.String))

<a name="element-assertions" />
# Element assertions

For more assertions see also [EspView](Element EspView#element-assertions).

### assertTextIs(String expected)

> Since Espresso Macchiato **0.1**

Check that the element has the expected text.

See also
* [Espresso Matcher withText(String)](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#withText(java.lang.String))

### assertHintTextIs(String expected)

> Since Espresso Macchiato **0.3**

Check that the element hint has the expected text.

See also
* [Espresso Matcher withHint(String)](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#withHint(java.lang.String))