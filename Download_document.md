### Document

#### Download a document

By default document is downloaded without history. To download it with history set `withHistory` option to `true`.

```javascript
api.document.download({
  token: 'your auth token',
  id: 'document id',
  options: { withHistory: true }, // false by default
}, (err, res) => {
  // handle error or process response data
});
```

More: [Full example](https://github.com/signnow/SignNowNodeSDK/blob/master/samples/snippets/downloadDocument.js), [CLI applet](https://github.com/signnow/SignNowNodeSDK/blob/master/bin/download-document.js)
