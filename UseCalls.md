# Using Calls
```js
myapp.createcall([myapp.permTypes.VIEW_PROFILE,myapp.permTypes.VIEW_FOLLOWING]).then((res) => {
    console.log(res);
}).catch((err) => {
    console.log(err);
})
```