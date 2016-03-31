> Since Espresso Macchiato **0.2**

Basic checks and assertions for a Dialog. Try first if one of the prepared dialogs fit your needs.

* [EspAlertDialog](Element EspAlertDialog)
* [EspPermissionDialog](Element EspPermissionDialog)

For more actions and assertions use the corresponding elements like title, message or buttons.
Dialog self has not many actions or checks.

**This element inherited all actions and assertions from [EspView](Element EspView).**

* [Match view](#match-view)
* [Element actions](#element-actions)
* [Element assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspDialog.spec()

> Since Espresso Macchiato **0.2**

Fluent element builder to specify his resources.

* **withRoot(int resource)** *optional* view id to assert a dialog is displayed.
* **withTitle(int resource)** *optional* title view id.
* **withMessage(int resource)** *optional* message view id.
* **withConfirmButton(int resource)** *optional* positive button id.
* **withDenyButton(int resource)** *optional* negative button id.
* **withCancelButton(int resource)** *optional* neutral button id.

Example

    new EspDialog(EspDialog.spec()
            .withRoot(android.support.design.R.id.parentPanel)
            .withTitle(android.support.design.R.id.alertTitle)
            .withMessage(R.id.message)
            .withConfirmButton(R.id.positive)
            .withDenyButton(R.id.negative)
            .withCancelButton(R.id.neutral));

### EspDialog(Spec spec)

> Since Espresso Macchiato **0.2**

Create element with given resources.

<a name="element-actions" />
# Element actions

For more actions use the corresponding elements like title, message or buttons.

For more actions see also [EspView](Element EspView#element-actions).

### dismiss()

> Since Espresso Macchiato **0.4**

Perform dismiss action on Dialog. This is like clicking outside of the Dialog Content instead any Dialog button.

<a name="element-assertions" />
# Element assertions

For more assertions use the corresponding elements like title, message or buttons.

For more assertions see also [EspView](Element EspView#element-assertions).