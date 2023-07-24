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
### Step 3 Creating a Call
Using the [Create Call](https://github.com/mewgem/mewgemlink/wiki/Creating-Calls) Function we make a call for a user to approve 
```js
await myapp.createcall([myapp.permTypes.VIEW_PROFILE])
```
Here we pass in an a array of [permTypes](https://github.com/mewgem/mewgemlink/wiki/permTypes) to specify what permissions we want from the user.
### Step 4 waiting for an approved call
Using the [on event](https://github.com/mewgem/mewgemlink/wiki/on-events) callback we can wait for when a user approves a call.
```js
myapp.on('approvecall', async (msg) => {
console.log("Call Approved")
})
```
### Step 5 Using the approved call
Using the code from above and adding a [Use Call](https://github.com/mewgem/mewgemlink/wiki/UseCalls) function. We can use a call once it is approved.
```js
myapp.on('approvecall', async (msg) => {
console.log("Call Approved")
await myapp.usecall(msg.call.callid,myapp.actions.GET_PROFILE)
})
```
Here we pass in the approved call id from the event and use a [Action Type](https://github.com/mewgem/mewgemlink/wiki/Actions) to tell the server what we want to do with the call.
### Step 6 checking for denied calls 
```js
  myapp.on('denycall',(msg) => {
    console.log(msg.call.user + " denied");
  })
```
## Final code
```js
const mgapp = require('mewgemlink');
const myapp = new mgapp('<APPID>','<APPTOKEN>');

main();
async function main(){
await myapp.connect()
await myapp.createcall([myapp.permTypes.VIEW_PROFILE])

myapp.on('approvecall', async (msg) => {
console.log("Call Approved")
await myapp.usecall(msg.call.callid,myapp.actions.GET_PROFILE)
})

myapp.on('denycall',(msg) => {
    console.log(msg.call.user + " denied");
})
}
```