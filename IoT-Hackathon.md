## WAMP - messaging from Tessel to anywhere

WAMP allows application components to **communicate across devices and languages**, including Tessel, NodeJS, the browser, Python, C#, Objective-C, C++, Java, PHP and Erlang! WAMP is a protocol which provides both the **RPC and PubSub** messaging pattern, so that any component can offer procedures for remote calling, call procedures, subscribe to topics and publish to them. WAMP is an open protocol, and there are open source implementations for a lot of languages.

## WAMP server for the IoT Hackathon

All WAMP messages are transmitted via a WAMP router. For the Microsoft IoT Hackathon we've set up an instance of Crossbar.io, an open source WAMP router, which you can use.

## Example code

You can find the full working code for a WAMP-on-Tessel, written during a Microsoft IoT hackathon,  on [GitHub](https://github.com/crossbario/crossbardemo/tree/master/crossbardemo/crossbardemo/iot/tessel/alarmapp), and use this as a basis for your hacking.

## Connecting to the WAMP router

Crossbar.io is reachable under

```
wss://demo.crossbar.io
```

To connect, below is boilerplate code & setup instructions for NodeJS and the browser. Copy & paste this - the only thing you need to individualize is the realm, see below:

## NodeJS

For NodeJS, you need to have the `autobahn` npm package installed.

```
var autobahn = require('autobahn');

// the WAMP connection to the Router
//
var connection = new autobahn.Connection({
   url: "wss://demo.crossbar.io/ws",
   realm: "replace_with_your_realm"
});

// fired when connection is established and session attached
//
connection.onopen = function (session, details) {

   session.subscribe("io.crossbar.iot.hack.test",
      function(args) {
         console.log(args[0]);
      });

   setInterval(function() {
      session.publish("io.crossbar.iot.hack.test", ["IoT hacked"])
   }, 2000)

};

// fired when connection was lost (or could not be established)
//
connection.onclose = function (reason, details) {
   console.log("Connection lost: " + reason);
}

// now actually open the connection
//
connection.open();
```

Note: You need to **run two instances to see events** since as a default Crossbar.io does not publish events to the publisher of the event itself (even if this is subscribed). 

## Browser

For a browser, you need to include [AutobahnJS](https://autobahn.s3.amazonaws.com/autobahnjs/latest/autobahn.js) in your HTML - either (for development purposes only) from the S3 link or local.

```
// the WAMP connection to the Router
//
var connection = new autobahn.Connection({
   url: "wss://demo.crossbar.io/ws",
   realm: "replace_with_your_realm"
});

// fired when connection is established and session attached
//
connection.onopen = function (session, details) {

   session.subscribe("io.crossbar.iot.hack.test",
      function(args) {
         console.log(args[0]);
      });

   setInterval(function() {
      session.publish("io.crossbar.iot.hack.test", ["IoT hacked"])
   }, 2000)

};

// fired when connection was lost (or could not be established)
//
connection.onclose = function (reason, details) {
   console.log("Connection lost: " + reason);
}

// now actually open the connection
//
connection.open();
```



Note: You need to **run two instances to see events** since as a default Crossbar.io does not publish events to the publisher of the event itself (even if this is subscribed). 

## Tessel 

The `autobahn` npm package does not seem to run on Tessel. 
For this reason, GitHub user `mykwillis` has created a minimalist version which has less features (but enough for most use cases). This is `wamp-tessel`- so install this instead.

```
npm install wamp-tessel
```

```
var autobahn = require('wamp-tessel');

// the WAMP connection to the Router
//
var connection = new autobahn.Connection({
   url: "wss://demo.crossbar.io/ws",
   realm: "replace_with_your_realm"
});

// fired when connection is established and session attached
//
connection.onopen = function (session, details) {

   session.subscribe("io.crossbar.iot.hack.test",
      function(args) {
         console.log(args[0]);
      });

   setInterval(function() {
      session.publish("io.crossbar.iot.hack.test", ["IoT hacked"])
   }, 2000)

};

// fired when connection was lost (or could not be established)
//
connection.onclose = function (reason, details) {
   console.log("Connection lost: " + reason);
}

// now actually open the connection
//
connection.open();
```

## Other languages

For other languages, see the [documentation](http://crossbar.io/docs/).

## Picking a realm

Realms are routing domains - messages are only transmitted within a single realm. Use an alphanumeric string to replace "replace_with_your_realm".

## Links

* [Crossbar.io documentation](http://crossbar.io/docs/)
* [AutobahnJS documentation](http://autobahn.ws/js/)
* [Tessel Alarm App](https://github.com/crossbario/crossbardemo/tree/master/crossbardemo/crossbardemo/iot/tessel/alarmapp) -created during a hackathon. Uses an acceleromter and camera module, has a browser frontend and a Python backend.