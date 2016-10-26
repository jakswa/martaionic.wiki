Ideas for work that could be tackled at the MARTA hackathon, if nothing else is looking interesting.

# Proximity-based Notifications

If you are like me, you always check train times when you're about to walk into a MARTA train station, in order to see if you need to walk faster for the train. This feature would remove the repeated effort of unlocking your phone and opening the app to view your usual station. This feature would detect that you are nearing the station, and locally fire a notification that gives that station's train times. We already have the station locations in a JSON file.

1. I imagine this feature taking affect only when the app isn't focused ('resumed'), and it'd require gathering GPS updates in background (low-power usage, if possible). [[possible plugin](https://github.com/mauron85/cordova-plugin-background-geolocation)]
2. I imagine this feature being something you opt into, similar to how you opt into starring a station. We could flesh out the top part of the station view to provide both starring/unstarring, and this "promixity notification" feature. The trigger distance could be customized, but a suggested preset (or presets) might be the way to go.

# MARTA API NPM Package

This app does a few main things with the API results. The API was built to handle lots of traffic. We could separate some of this functionality out into an easy-to-use NPM package, that does some grunt work out of the box. Given the `Trains` class within this package, some example functions could be:
```
Trains.stationsNear(latitude, longitude, [maxResults])
Trains.subscribe(callback)
```

# Rewriting in Ionic 2 (+ Angular 2)

This one is self explanatory (and probably big). I do not know how crazy this'll get, but I imagine possibly adopting some new things like ES6/typescript/etc.