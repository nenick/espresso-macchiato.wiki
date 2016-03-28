> Since Espresso Macchiato **0.1**

Take this as base class for new page objects. Recommend is to give your activity root layout a unique id to safely check page visibility.

**This element inherited all actions and checks from [EspView](Element EspView).**

## Match view

### byId

> Since Espresso Macchiato **0.1**

Create new page object with given root layout id. 
Use it if creating a new page class would be to much.

### resource id constructor

> Since Espresso Macchiato **0.1**

Specify this element by his id.

### custom matcher constructor

> Since Espresso Macchiato **0.2**

Use this element with more specific matcher.