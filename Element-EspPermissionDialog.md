> Since Espresso Macchiato **0.2**

Checks and assertions for a permission request dialog. For pre marshmallow version mostly all functions are disabled to avoid errors.

* [Match view](#match-view)
* [Element actions](#element-actions)
* [Element assertions](#element-assertions)

<a name="match-view" />
# Match view

### EspPermissionDialog.build(String ... permissions)

> Since Espresso Macchiato **0.2**

Create element. Will fail if no expected permissions are specified because its hard to detect when test run crash for deny a granted permission.

### EspPermissionDialog(String ... permissions)

> Since Espresso Macchiato **0.2**

Create element. Will fail if no expected permissions are specified because its hard to detect when test run crash for deny a granted permission.

<a name="element-actions" />
# Element actions

### allow()

> Since Espresso Macchiato **0.2**

Perform click on allow permission button. This will fail if no permission dialog is shown.

See also

* [UiAutomator UiObject click()](http://developer.android.com/reference/android/support/test/uiautomator/UiObject.html#click())

### deny()

> Since Espresso Macchiato **0.2**

Perform click on deny permission button. This will fail if no permission dialog is shown.

> Throws IllegalStateException if you have this permission already granted. Otherwise app would be restarted and let current and all following tests fail. You can safely remove current permissions with [EspPermissionsTool](Tool EspPermissionsTool) and then test deny permission situation.

See also

* [UiAutomator UiObject click()](http://developer.android.com/reference/android/support/test/uiautomator/UiObject.html#click())
* [Android ContextCompat checkSelfPermission(Context context, String permission)](http://developer.android.com/reference/android/support/v4/content/ContextCompat.html#checkSelfPermission(android.content.Context, java.lang.String))