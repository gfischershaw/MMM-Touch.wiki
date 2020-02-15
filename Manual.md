## I. Install
```sh
cd <YOUR_MAGIC_MIRROR_DIRECTORY>/modules
git clone https://github.com/eouia/MMM-Touch
```

## II. Configuration

### Simple
For the test or just for default predefined commands only.
```js
{
  module: "MMM-Touch",
  position: "top_right",
}
```

### Details & Defaults
> You don't need to use all these values. All these values are defined as default. Just pick up what you need then redefine in your config.js

```js
config: {
  debug: false, // If set as true, it will show more detailed logs.
  useDisplay: true, // if you don't want to show current mode and command, set it to false. You can control this on runtime.
  threshold: {
    moment_ms: 1000 * 0.5, // TAP and SWIPE should be quicker than this.
    press_ms: 1000 * 3, // PRESS should be longer than this.
    move_px: 50, // MOVE and SWIPE should go further than this.
    pinch_px: 50, // Average of traveling distance of each finger should be more than this for PINCH
    rotate_dg: 20, // Average rotating angle of each finger should be more than this for ROTATE
  },
  defaultMode: "default", // default mode of commands sets on startup.
  gestureCommands: {}, // See next section.
  onNotification: () => {} // Special callback function for when you need something on notification received. Usually don't mind this.
}
```

### gestureCommands
This module can have several `modes` in different situations.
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
Each mode can have some definition about gesture and what to do on its triggering.
```js
gestureCommands: {
  "for_newsfeed": {
    "MOVE_LEFT_1": (commander, gesture) {
      commander.sendNotification("ARTICLE_PREVIOUS")
    },
    "MOVE_RIGHT_1": (commander, gesture) {
      commander.sendNotification("ARTICLE_NEXT")
    },
  },
  ...
}
```
With this example, you can emit `ARTICLE_NEXT` notification when you move 1 finger to right on the touchscreen if current mode would be `for_newsfeed`.
Your command would have 2 arguments - `commander`, `gesture`.
You can learn how to change `mode`, and about `gesture` and `commander` arguments later.
### Default `gestureCommands`
```js
gestureCommands: {
  "default": {
    "TAP_1": (commander) => {
      commander.sendNotification("SHOW_ALERT", {
        title: "TOUCH Test.",
        timer: 3000,
      })
    },
    "PRESS_1": (commander) => {
      commander.getModules().forEach((m)=>{m.hide()})
      commander.setMode("hidden")
    }
  },
  "hidden": {
    "PRESS_1": (commander) => {
      commander.getModules().forEach((m)=>{m.show()})
      commander.setMode("default")
    }
  }
},
```
Default prepared gestures are `PRESS_1` for toggling to hide/show modules and `TAP_1` for testing alert.

### command
Each command would have this structure;
```js
"GESTURE_FINGERS": callbackfunction (commander, gesture)
```
So, you can define your custom command for tapping with 1 finger, like this;
```js
"TAP_1": (commander, gesture) => {
  console.log("tapping!")
  commander.sendNotification("SHOW_ALERT", {title:"I Tapped for " + gesture.duration + "sec.", timer:1000})
},
```

### argument : `commander`
`commander` is a helper class object to do various actions in your command callback function.
Here are what can you do with `commander`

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
- `commander.getModules()` : To get all MM modules.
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


### argument : `gesture`

Here is the structure of `gesture` object. When your gesture `TAP1` is recognized, the `gesture` object will have properties similar to this.
```js
{
  fingers:1,
  gesture:"TAP",
  direction:"RIGHT",
  distance:0.45703125,
  duration:120.10000000009313,
  target: HTMLDOMObject, // Which DOM touch starts
  path: [HTMLDOMObject, HTMLDOMObject, ...],  // Deep HTML DOM Tree of target
  //pinchSum : 123.456, // on `PINCH`, this value will be included. This means the sum of distance of pinching fingers
  //degree : 23.45, // on `ROTATE`, this value will be included. This means the average degree of rotation of each finger.
}
```
Usually, you don't need to care about this object. But to control more detail, For example, when you need a velocity of your gesture, you can use this object.


### onNotification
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

## III. Notification
Other modules can control this module with `notification`.

### **`TOUCH_USE_DISPLAY`** 
- `payload:true|false` : To show/hide detected gestures on MM screen.
```js
this.sendNotification("TOUCH_USE_DISPLAY", false)
```

### **`TOUCH_GET_MODE`**
- `payload: (mode)=>{}` : To get current mode with callback function.
```js
this.sendNotification("TOUCH_GET_MODE", (mode)=> {
  console.log(mode)
})
```

### **`TOUCH_SET_MODE`**
- `payload: String` : To set mode
```js
this.sendNotification("TOUCH_SET_MODE, "default")
```

### **`TOUCH_REGISTER_COMMAND`**
- `payload: {mode, gesture, callback}` : To register new command on runtime dynamically
```js
this.sendNotification("TOUCH_REGISTER_COMMAND", {
  mode: "default",
  gesture: "PRESS_2",
  func: (commander) => {
    commander.shellExec("sudo shutdown now")
  }
})
```

### **`TOUCH_FORCE_COMMAND`**
- `payload: {mode, gestureObject}` : To execute command by force 
```js
this.sendNotification("TOUCH_FORCE_COMMAND", {
  mode: "default",
  gestureObject: {
    gesture: "TAP",
    fingers: "1",
  }
}
```

### **`TOUCH_CANCEL`**
To cancel the current gesture. (New gesture detection will be started after all fingers releasing.)
```js
this.sendNotification("TOUCH_CANCEL")
```

## IV. Gestures
### `TAP` and `PRESS`
- **`TAP`** : Since the first touch, when last releasing happens in 0.5s (defined in configuration) and fingers are traveling not so far, the `TAP` event will occur. 
- **`PRESS`** : When you are pressing fingers for 3s (defined in configuration), even without releasing, the `PRESS` will occur. (like `power` button of electronic appliances). If you want to make `PRESS` event again, release fingers then do the gesture again. (not continuously)

### `SWIPE` and `MOVE`
- **`SWIPE`** : Similar to `TAP`, but fingers are traveled and released in some distances(>50px) and time(<0.5s), `SWIPE` event will occur.
- **`MOVE`** : Unlike `SWIPE`, Without releasing, `MOVE` events could occur. it is continuously. So, you can activate gesture `LEFT-LEFT-LEFT...` without finger releasing. It would be useful when you need continuous control like changing volume seamlessly.

### `PINCH` and `ROTATE`
- **`PINCH`** : Similar to `MOVE`. This is continuously recognizable. The average distance of traveling of each finger from centroid should be over the threshold value.
- **`ROTATE`** : The same. Your 2 fingers would make a `vector`. The angle(degree) between your `start vector` and `end vector` should be over the threshold value. This is continuously recognizable without releasing also.



## V. Possible issues
> If you have some troubles, first set `debug:true` to get detail information. (In your front-end dev-console.)

### `Tap` vs `Click`, event bubbling
If finger-touch starts on some element that has already `onclick` event, Touch gesture will not starts. However, JS and HTML DOM are very sophisticated, there could be a possibility of unrecognition on complex DOM trees. If possible, to start touching on the empty area is recommended.

There could be another possibility of event bubbling besides `onclick`. If happens, report me.

### DOM refreshing issue
Similar to the previous issue. If the `DOM`(module or element) where your touch starts is updated/removed during the movement, Gesture might be lost. So, start touching in a safe area (e.g: empty space).

### Rotate?
I'm not good at Math. so my algorithm for determining `rotation` might be wrong. I can't calculate more than 2 fingers rotation. If anyone can deal, feel free to make PR.



