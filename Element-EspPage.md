> Since Espresso Macchiato **0.1**

Take this as base class for new page objects. Recommend is to give your activity root layout a unique id to safely check that a specific page is currently shown.

**This element inherited all actions and checks from [EspView](Element EspView).**

<a name="match-view" />
# Match view

### EspPage.byId(int)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspView(int resourceId)

> Since Espresso Macchiato **0.1**

Create element with base matcher for given id.

### EspView(Matcher<View> base)

> Since Espresso Macchiato **0.2**

Create element with custom base matcher. 
This may be a single matcher or any collections like [Hamcrest allOf(Matcher)](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(java.lang.Iterable))