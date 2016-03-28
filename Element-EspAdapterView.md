> Since Espresso Macchiato **0.3**

Base for checks and assertions for a AdapterView. Recommend is to use more specific elements like [EspListView](Element EspListView). For actions and assertions with AdapterView items see [EspAdapterViewItem](Element EspAdapterViewItem)

**This element inherited all actions and checks from [EspView](Element EspView).**

* [Match view](#match-view)
* [Element actions](#element-actions)
* [Element assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspAdapterView.byId(int)

> Since Espresso Macchiato **0.3**

Create element with base matcher for given id.

### EspAdapterView(int resourceId)

> Since Espresso Macchiato **0.3**

Create element with base matcher for given id.

### EspAdapterView(Matcher<View> base)

> Since Espresso Macchiato **0.3**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))

<a name="element-actions" />
# Element actions

For actions with AdapterView items see [EspAdapterViewItem](Element EspAdapterViewItem)

For more actions see also [EspView](Element EspView#element-actions).

<a name="element-assertions" />
# Element assertions

For assertions with AdapterView items see [EspAdapterViewItem](Element EspAdapterViewItem)

For more assertions see also [EspView](Element EspView#element-assertions).

### assertItemCountIs(int expected)

> Since Espresso Macchiato **0.3**

Check that the AdapterViews adapter has expected item count.