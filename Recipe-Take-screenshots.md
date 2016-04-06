# Take screenshot

> Since Espresso Macchiato 0.4

You can take a screenshot every time.

    EspScreenshootTool.takeWithName("short description");

With [EspFindTestClassFunction](Test Base EspFindTestClassFunction) can you access the current test class and method name.

    StackTraceElement testClass = EspFindTestClassFunction.apply(Thread.currentThread().getStackTrace());
    String className = testClass.getClassName().substring(testClass.getClassName().lastIndexOf(".") + 1);
    String methodName = testClass.getMethodName();
See also

* [EspScreenshotTool](Tool EspScreenshotTool)
* [EspFindTestClassFunction](Test Base EspFindTestClassFunction)

# Take screenshot when test fails

> Since Espresso Macchiato 0.4

Use a custom failure handler when a test fails and take a screenshot from the current situation.

> Note: Our [EspressoTestBase](Test Base EspressoTestBase) class takes already a screenshot when test failed.

    public class CustomFailureHandler implements FailureHandler {
        private final FailureHandler delegate;

        public CustomFailureHandler(Context targetContext) {
            delegate = new DefaultFailureHandler(targetContext);
        }

        @Override
        public void handle(Throwable error, Matcher<View> viewMatcher) {
            try {
                StackTraceElement testClass = EspFindTestClassFunction.apply(Thread.currentThread().getStackTrace());
                String className = testClass.getClassName().substring(testClass.getClassName().lastIndexOf(".") + 1);
                String methodName = testClass.getMethodName();

                ScreenShot.takeWithName("Failed-" + className + "." + methodName);
            } catch (Exception e) {
                Log.e("EspressoMacchiato", "Could not create an image of the current screen.", e);
            }

            delegate.handle(error, viewMatcher);
        }
    }

and register your custom error handler

    @Before
    public void setupEspresso() {
        Espresso.setFailureHandler(new CustomFailureHandler(getActivity()));
    }

See also

* [EspScreenshotTool](Tool EspScreenshotTool)
* [EspFindTestClassFunction](Test Base EspFindTestClassFunction)
* [EspScreenshotFailureHandler](Test Base EspScreenshotFailureHandler)
* [Espresso FailureHandler](http://developer.android.com/reference/android/support/test/espresso/FailureHandler.html)
* [Espresso setFailureHandler(FailureHandler)](http://developer.android.com/reference/android/support/test/espresso/Espresso.html#setFailureHandler(android.support.test.espresso.FailureHandler))

# Screenshots on device

pull screenshots (use your own package id)

    adb pull /storage/emulated/0/Android/data/de.nenick.espressomacchiato/cache/test-screenshots .

delete screenshots (use your own package id)

    adb shell rm /storage/emulated/0/Android/data/de.nenick.espressomacchiato/cache/test-screenshots/*

Path examples

* **Android 23 Emulator created with AndroidStudio AVD Manager**

   `/storage/emulated/0/Android/data/de.nenick.espressomacchiato/cache/test-screenshots`

* **Android 23 Emulator created with -c 512M flag**

   `/mnt/sdcard/Android/data/de.nenick.espressomacchiato/cache/test-screenshots`

* **Android 23 Emulator started with -sdcard flag** (folder 1AF4-1505/ does change)

   `/storage/1AF4-1505/Android/data/de.nenick.espressomacchiato/cache/test-screenshots`

* **Old Android Version Emulator** (e.g. Android 8)

   The package name changes from `de.nenick.espressomacchiato` to `de.nenick.espressomacchiato.test`