> Since Espresso Macchiato **0.1**

Take this as base class for new page objects. A page could be an activity, fragment or just a partial view. Recommend is to give your root layout a unique id to safely check that a specific page is currently shown.

**This element inherited all actions and checks from [EspView](Element EspView).**

* [Match view](#match-view)
* [Element actions](#element-actions)
* [Element assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspPage.byId(int)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspPage(int resourceId)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspPage(Matcher<View> base)

> Since Espresso Macchiato **0.2**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))

<a name="element-actions" />
# Element actions

For more actions see also [EspView](Element EspView#element-actions).

<a name="element-assertions" />
# Element assertions

For more assertions see also [EspView](Element EspView#element-assertions).
