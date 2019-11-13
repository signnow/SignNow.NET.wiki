### OAuth 2.0

#### Verify access token

```javascript
api.oauth2.verify({
  token: 'your auth token',
}, (err, res) => {
  // handle error or process response data
});
```

More: [CLI applet](https://github.com/signnow/SignNowNodeSDK/blob/master/bin/verify-access-token.js)
