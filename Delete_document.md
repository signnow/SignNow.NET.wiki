### Document

#### Delete a document

By default document invites are not cancelled during deletion. To cancel all document invites set `cancelInvites` option to `true`.

```javascript
api.document.remove({
  token: 'your auth token',
  id: 'document id',
  options: {
    cancelInvites: true, // false by default
  },
}, (err, res) => {
  // handle error or process response data
});
```

More: [CLI applet](https://github.com/signnow/SignNowNodeSDK/blob/master/bin/remove-document.js)
