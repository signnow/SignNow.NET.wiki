### Oauth 2.0

#### Refresh access token

```javascript
api.oauth2.refreshToken({
  refresh_token: 'your refresh token',
}, (err, res) => {
  // handle error or process response data
});
```

More: [CLI applet](https://github.com/signnow/SignNowNodeSDK/blob/master/bin/refresh-token.js)
