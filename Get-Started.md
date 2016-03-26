To get started you can also look at this [example project](https://github.com/nenick/espresso-macchiato/tree/master/sampleapp).

### Add Espresso Macchiato to your project

Add custom repository

    maven { url = "https://dl.bintray.com/nenick/maven/" }

Add test dependency

    // see bintray badged for latest version
    androidTestCompile ('de.nenick:espresso-macchiato:x.x.x')

Add additional test dependency when your need permission handling

    androidTestCompile 'com.android.support.test.uiautomator:uiautomator-v18:2.1.2'

### Create your first page

(TODO)