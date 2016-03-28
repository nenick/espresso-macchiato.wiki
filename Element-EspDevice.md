> Since Espresso Macchiato **0.2**

Provide some common actions and checks which you can do with a device.

* [Match View](#match-view)
* [Element Actions](#element-actions)
* [Element Assertions](#element-assertions)

<a name="match-view" />
# Match view

### root

> Since Espresso Macchiato **0.2**

Use this to access device actions and checks.

<a name="element-actions" />
# Element actions

### clickBackButton

> Since Espresso Macchiato **0.2**

Perform back button click so that the onBackPressed() method is called for the current activity.

> Warning: When you back press on your root activity then your application becomes closed. Close the application let current and all following tests fail. You can avoid closing your application with the [Dummy Launcher](Recipe Dummy Launcher) concept.

See also

* [Recipe Dummy Launcher](Recipe Dummy Launcher)
* [Espresso.pressBack()](http://developer.android.com/reference/android/support/test/espresso/Espresso.html#pressBack())

### rotateToPortrait

> Since Espresso Macchiato **0.2**

Rotate the device to portrait mode. 
Waits until device has expected state to avoid flaky tests.

### rotateToLandscape

> Since Espresso Macchiato **0.2**

Rotate the device to landscape mode. 
Waits until device has expected state to avoid flaky tests.

### closeSoftKeyboard

> Since Espresso Macchiato **0.2**

Close the soft keyboard.

Its recommend to close the soft keyboard after tests run which could open it.
Opened keyboards are sometimes not closed between tests and may result in flaky tests.

> Warning: Close and open soft keyboard may take some time and Espresso don't wait for finish it. Remember this if you have flaky tests with not displayed elements.

See also

* [Espresso.closeSoftKeyboard()](http://developer.android.com/reference/android/support/test/espresso/Espresso.html#closeSoftKeyboard())

<a name="element-assertions" />
# Element Assertions

### assertOrientationIsPortrait

> Since Espresso Macchiato **0.2**

Check that the current activity orientation is in state portrait.

### assertOrientationIsLandscape

> Since Espresso Macchiato **0.2**

Check that the current activity orientation is in state landscape.

### assertSoftKeyboardIsOpen

> Since Espresso Macchiato **0.2**

Check that the soft keyboard is open.

> Warning: Espresso don't wait for keyboard open/close actions so this method have a fixed delay to avoid flaky tests. You can change the delay by changing EspDevice.DELAY_TO_CHANGE_KEYBOARD_STATE

### assertSoftKeyboardIsClosed

> Since Espresso Macchiato **0.2**

Check that the soft keyboard is closed.

> Warning: Espresso don't wait for keyboard open/close actions so this method have a fixed delay to avoid flaky tests. You can change the delay by changing EspDevice.DELAY_TO_CHANGE_KEYBOARD_STATE