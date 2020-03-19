# How am I going to build in 3 layers?
To make a progressive web app, I am going to focus on this 3 layers:

## 1. The functional, reliable layer
At this layer I focus on the basic functionality of my application:
* The HTML structure should be semantic. This makes it more readable. Besides, this offers a better UX for screenreaders and navigating through the app.
* Check the CSS code. Not all of the properties are supported by all the browsers / devices. Think about using hover and focus: some properties are meant for a different device. Don't forget that CSS has different versions. Control which browsers support which properties.
* You can also check your application on different browsers and devices. Tip: use Browserstack or Webview to test your application.
* Not all of the devices / browsers are supporting JavaScript. So use as less JavaScript as possible. Otherwise, make a 'fallback' with HTML & CSS.
* What if your network connection is bad or stops? Save data (from the completed input form) on the server, so it doesn't get lost.

## 2. The usable layer (design patterns)
At this layer, I focus on the interaction part of my application:


## 3. The pleasurable (enhanced) layer
At this layer