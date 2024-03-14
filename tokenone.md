## Action: Configure ZAP to use your auth token

The easiest way to do this will be via [Authentication env vars](https://www.zaproxy.org/docs/authentication/handling-auth-yourself/#authentication-env-vars)

#### Background

Your app is an API with no login page, but you do have a single authentication token which you need to supply in a header.