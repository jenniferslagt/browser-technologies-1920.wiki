To make a progressive web app, I am going to focus on this 3 layers:

## 1. The functional, reliable layer
At this layer I focus on the basic functionality of my application:
* The HTML structure should be semantic. This makes it more readable. Besides, this offers a better UX for screenreaders and navigating through the app.
* Check the CSS code. Not all of the properties are supported by all the browsers / devices. Think about using hover and focus: some properties are meant for a different device. Don't forget that CSS has different versions. Control which browsers support which properties.
* You can also check your application on different browsers and devices. Tip: use Browserstack or Webview to test your application.
* Not all of the devices / browsers are supporting JavaScript. So use as less JavaScript as possible. Otherwise, make a 'fallback' with HTML & CSS.
* What if your network connection is bad or stops? Save data (from the completed input form) on the server, so it doesn't get lost.
* Make it more reliable by making the content effective. It must help user to make decisions.

## 2. The usable layer (design patterns)
At this layer, I focus on the interaction part of my application:
* I will think about the user's abilities. Which interactions are familiar and can be added to my app? Well, in this case I am going to add some basic familiar functions. Think about completing a form, or clicking on a button. Everybody understands this.
* I am also thinking about the meaning of an interaction. It consists of three parts: trigger, rule and feedback. For example, the form and the color (and maybe even a hover) of a button can trigger an action from the user. The rule is that you can actually 'click' on it. The feedback is that somethings happens; maybe you'll navigate to another page.
* At last, show the right information at each page. In my case, I am trying to add the 'one user action per screen' method to accomplish this goal.

## 3. The pleasurable (enhanced) layer
At this layer I am going to make my app 'delightful':
* In this case, I will add more 'character' to my application. I want to make it more 'alive' by adding some animations and transitions which also improve the interaction.
* I am also going to add some enhancements. My app is actually meant for mobile devices. So I want to make use of this by adding gestures. I also want to add a share button which shows only the installed apps on your phone.
* In short: make it fun!

## Sources
* [HTML: The Inaccessible Parts](https://daverupert.com/2020/02/html-the-inaccessible-parts/)
* [https://24ways.org/2017/accessibility-through-semantic-html/](https://24ways.org/2017/accessibility-through-semantic-html/)
* [The Role of Enhancement in Web Design](https://www.nngroup.com/articles/enhancement/)
* [A Theory of User Delight: Why Usability Is the Foundation for Delightful Experiences](https://www.nngroup.com/articles/theory-user-delight/)
