# gestureCommands
This module can have several `modes` for different situations.
```js
gestureComands: {
  "default": {
    ... // gestures under `default` mode
  },
  "some_mode": {
    ... // gestures under `some_mode` mode. For example, you can define different commands set for other situation.
  },
  ...
}

```
Each mode can have some gestures definition and what to do.
```js
gestureCommands: {
  "for_newsfeed": {
    "LEFT_1": (commander, gesture) {
      commander.sendNotification("ARTICLE_PREVIOUS")
    },
    "RIGHT_1": (commander, gesture) {
      commander.sendNotification("ARTICLE_NEXT")
    },
  },
  ...
}
```
With this example, you can emit `ARTICLE_NEXT` notification when you move 1 finger to right on the touchscreen if current mode would be `for_newsfeed`.
Your command would have 2 arguments - `commander`, `gesture`.
You can learn how to change `mode`, and about `gesture` and `commander` arguments later.

# command
Each command would have this structure;
```js
"GESTURE_FINGERS": callbackfunction (commander, gesture)
```
So, you can define your custom command for tapping 1 finger like this;
```js
"TAP_1": (commander, gesture) => {
  console.log("tapping!")
  commander.sendNotification("SHOW_ALERT", {title:"I Tapped for " + gesture.duration + "sec.", timer:1000})
},
```

# argument : `commander`
`commander` is a helper class object to do various actions in your command callback function.
Here are what you do with `commander`
- `commander.sendNotification(noti, payload)` : You can emit any notifications with this method.
```js
commander.setNotification("SHOW_ALERT", {title: "test"})
```
- `commander.shellExec(shellCommand)` : You can execute shell command for external script or command with this method.
```js
commander.shellExec("sudo reboot now")
```
- `commander.getModule(moduleName | null)` : you can get any specific MM module object by this. (if `null`, `MMM-Touch` will be returned.)
```js
var module = commander.getModule("clock")
module.hide()
```
- `commander.getModules()` : All MM modules.
```js
var modules = commander.getModules()
modules.forEach((module)=> {module.hide()})
```
- `commander.setMode(modeName)` : You can change mode of gestureCommands with this method.
```js
commander.setMode("default")
```
- `commander.getMode()` : To get current mode.
```js
var currentMode = commander.getMode()
console.log(currentMode)
```
- `commander.forceCommand(mode, gestureObject)` : You can execute specific command by force.
```js
commander.forceCommand("default", {gesture:"TAP", fingers:"1"})
```


# argument : `gesture`

Here is the structure of `gesture` object. When your gesture `TAP1` is recognized, the `gesture` object will have properties similar with this.
```js
{
  fingers:1,
  gesture:"TAP",
  direction:"RIGHT",
  distance:0.45703125,
  duration:120.10000000009313,
  //pinchSum : 123.456, // on `PINCH`, this value will be included. This means the sum of distance of pinching fingers
  //degree : 23.45, // on `ROTATE`, this value will be included. This means the average degree of rotation of each finger.
}
```
Usually you don't need to care about this object. But If you want more detail conditions, use this. (For example, when you need a velocity of your gesture.)


# onNotification
Sometimes you need to change mode by notification from other modules. You can use this feature for that purpose (of course, could be more than that)
```js
onNotification: (commander, notification, payload, sender)=> {
  if (notification == "SPOTIFY_UPDATE_PLAYING") {
    if (payload == true) commander.setMode("mode_spotify")
    if (payload == false && commander.getMode() == "mode_spotify") commander.setMode("default")
  }
  if (notificaiton == "PAGE_CHANGED" && payload == 2) {
    commander.setMode("page2")
  }
  ...
}
```