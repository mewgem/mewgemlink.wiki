# Getting started
## Making an app
First you will need a MewGem app. _Currently not available_
## Setting up code
### Step 1 import
We import the module then use the [App Constructor](https://github.com/mewgem/mewgemlink/wiki/App-Constructor) to make the new app to connect.
```js
const mgapp = require('mewgemlink');
const myapp = new mgapp('<APPID>','<APPTOKEN>');
```
### Step 2 Connecting the app
Using the [Connect](https://github.com/mewgem/mewgemlink/wiki/Connect) Function we will connect and auth the app to MewGems servers
```js
await myapp.connect()
```