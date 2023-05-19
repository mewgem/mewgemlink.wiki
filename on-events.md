# Call Events
## Approve Call
This Event is called when the user Authorizes your app!
```js
  myapp.on('approvecall',(msg) => {
    // code
  });
```
## Deny Call
This Event is called when the user Reject perms for your app!
```js
  myapp.on('denycall',(msg) => {
    // code
  });
```