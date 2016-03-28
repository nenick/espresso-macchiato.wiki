> Since Espresso Macchiato **0.3**

Checks and assertions for a ListView. For actions assertions with ListView items see [EspListViewItem](Element EspListViewItem)

**This element inherited all actions and checks from [EspAdapterView](Element EspAdapterView).**

* [Match view](#match-view)
* [Element actions](#element-actions)
* [Element assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspListView.byId(int)

> Since Espresso Macchiato **0.3**

Create element with base matcher for given id.

### EspListView(int resourceId)

> Since Espresso Macchiato **0.3**

Create element with base matcher for given id.

### EspListView(Matcher<View> base)

> Since Espresso Macchiato **0.3**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))

<a name="element-actions" />
# Element actions

For actions with ListView items see [EspListViewItem](Element EspListViewItem)

For more actions see also [EspAdapterView](Element EspAdapterView#element-actions).

<a name="element-assertions" />
# Element assertions

For assertions with ListView items see [EspListViewItem](Element EspListViewItem)

For more assertions see also [EspAdapterView](Element EspAdapterView#element-assertions).