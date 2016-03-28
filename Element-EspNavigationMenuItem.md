> Since Espresso Macchiato **0.1**

Checks and assertions for a NavigationView menu item.

**This element inherited all actions and checks from [EspView](Element EspView).**

* [Match view](#match-view)
* [Element actions](#element-actions)
* [Element assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspNavigationMenuItem.byText(int)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given text.

### EspNavigationMenuItem(String itemText)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given text.

### EspNavigationMenuItem(Matcher<View> base)

> Since Espresso Macchiato **0.1**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))

<a name="element-actions" />
# Element actions

For more actions see also [EspView](Element EspView#element-actions).

<a name="element-assertions" />
# Element assertions

For more assertions see also [EspView](Element EspView#element-assertions).

### assertIsSelected

> Since Espresso Macchiato **X.X**

Check that the menu item is in state selected.

See also
* [Espresso Matcher isChecked()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#isChecked())

### assertIsNotSelected

> Since Espresso Macchiato **X.X**

Check that the menu item is not in state selected.

See also
* [Espresso Matcher isNotChecked()](http://developer.android.com/reference/android/support/test/espresso/matcher/ViewMatchers.html#isNotChecked())