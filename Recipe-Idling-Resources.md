(in progress!)

Must be implemented in your application.

    compile 'com.android.support.test.espresso:espresso-idling-resource:2.2.2'

Basic counting idling resource example

    public class MyIdlingResource implements IdlingResource {

        private int count = 0;
        private ResourceCallback callback;

        public void increment() {
            count++;
        }

        public void decrement() {
            count--;
            if(count < 0) throw new IllegalStateException();
            if(count == 0 && callback != null) callback. onTransitionToIdle() 
        }

        @Override public String getName() {
            return MyIdlingResource.class.getSimpleName();
        }

        @Override public boolean isIdleNow() {
            return count == 0;
        }

        @Override public void registerIdleTransitionCallback(ResourceCallback resourceCallback) {
            this.callback = resourceCallback;
        }
    }

Register

    Espresso.registerIdlingResources(myIdlingResource);

Usage is

    public void myAsyncMethod() {
        myIdlingResource.increment();
        ... tasks ...
        myIdlingResource.decrement();
    }

More stable usage example

    public void myAsyncMethod() {
        try {
            myIdlingResource.increment();
            ... tasks ...
        } finally {
            myIdlingResource.decrement();
        }
    }

### CountingIdlingResource from contrib

To much unused dependencies for your application. 

### See also

* https://google.github.io/android-testing-support-library/docs/espresso/advanced/index.html#using-registeridlingresource-to-synchronize-with-custom-resources
* http://developer.android.com/reference/android/support/test/espresso/IdlingResource.html
* http://developer.android.com/reference/android/support/test/espresso/contrib/CountingIdlingResource.html