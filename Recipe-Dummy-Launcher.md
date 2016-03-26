Avoid that your app is closed when you back press on your root activity.

Create an activity with an button to start your start activity. In your Espresso Tests use this activity as start activity. Now when you press back button on your typically start activity this dummy launcher activity is shown instead of closing your application.