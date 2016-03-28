> Since Espresso Macchiato **0.3**

Checks and assertions for AdapterView entries including ChildViews and AdapterItems. Recommend is to use more specific elements like [EspListViewItem](Element EspListViewItem)

**This element inherited all actions and checks from [EspView](Element EspView).**

* [Match view](#match-view)
* [Element assertions](#element-assertions)
* [Element actions](#element-actions)

<a name="match-view" />
# Match view

### EspAdapterViewItem.byText(String text, String property)

> Since Espresso Macchiato **0.3**

Create element with base matcher for given text at target adapter item property.

### EspAdapterViewItem(String text, String property)

> Since Espresso Macchiato **0.3**

Create element with base matcher for given text at target adapter item property.

### onRow(Object value, String property)

> Since Espresso Macchiato **0.3**

Find adapter item with expected value at target adapter item property.

<a name="element-actions" />
# Element actions

For more actions see also [EspView](Element EspView#element-actions).

### scrollTo()

> Since Espresso Macchiato **0.3**

Perform scroll action to specified item.

<a name="element-assertions" />
# Element assertions

For more assertions see also [EspView](Element EspView#element-assertions).