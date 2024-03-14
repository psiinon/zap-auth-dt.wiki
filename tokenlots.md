## Action: Configure ZAP to use multiple auth tokens

You can do this using one of:
* [Scripts](https://www.zaproxy.org/docs/authentication/handling-auth-yourself/#scripts)
* [Replacer Rules](https://www.zaproxy.org/docs/authentication/handling-auth-yourself/#replacer-rules)

#### Background

Your app is an API with no login page, but you do have a multiple authentication tokens which you need to supply in headers.