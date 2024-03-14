## Action: Follow Other Guides

Your app is "traditional" i.e. it does not make heavy use of JavaScript.
You should therefore be able to use the [Traditional Spider](https://www.zaproxy.org/docs/desktop/addons/spider/) which does not make use of browsers.

However be aware that the [DOM XSS Scan Rule](https://www.zaproxy.org/docs/desktop/addons/dom-xss-active-scan-rule/) does make use of browsers, and so this will probably not be able to perform authenticated attacks unless you use Selenium based authentication.

* Guide: [Authenticate](https://www.zaproxy.org/docs/authentication/)
* Blog: [Authenticating Using Selenium](https://www.zaproxy.org/blog/2023-02-01-authenticating-using-selenium/)
* Video: [Automation Intro to Auth](https://play.vidyard.com/zwWm4qMRc8wD2KAgozvC5t)
* Video: [Automation Simple Auth Bodgeit](https://play.vidyard.com/iErtsKxpwKn4m8iRoovtH9)
* Video: [Automation Simple Auth JuiceShop](https://play.vidyard.com/igf3A8UdZ6QAGiFjEpLH86)
* Video: [Automation Auth Scripts](https://play.vidyard.com/gYz7LxioR54i2gY9Ze7c4F)