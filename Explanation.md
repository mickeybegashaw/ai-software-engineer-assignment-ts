## the bug 
was happening on the http.client request and it is because not refreshing token when the token was plain object. so this cause the request to be sent with no autorization header.

so i changed

this
 ```
    if (
        !this.oauth2Token ||
        (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)
      ) {
        this.refreshOAuth2();
      }

```

to this

```
   if (
        !this.oauth2Token ||
        !(this.oauth2Token instanceof OAuth2Token)|| this.oauth2Token.expired
      ) {
        this.refreshOAuth2();
      }

````
