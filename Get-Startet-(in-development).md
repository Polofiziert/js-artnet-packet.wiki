# Introduction
jap is made out of the jap wrapper obj that gives you access to the Art-Net functionality:
- artnetProtocol
- artnetDiscover
- artnetDmxLoop
- artnetNodeManager
- artnetHelper

**artnetProtocol**
sends and receives artnet udp packets from an given or created socket.

**artnetDiscover**
Starts a loop sending artPoll packets and replies with artPollReply packets on received artPoll packets.
This enables discovery of the running packet by other Art-Net devices.

**artnetDmxLoop**
Starts a loop sending artDmx packets for one universe.

**artnetNodeManager**
Takes artPoll events from artnetProtocol and biulds an library of the connected nodes in the network.

**artnetHelper**
Little helper functions for you.

# Include the Package
```js
const { jap } = require("./src/jap")
let japArtnet = new jap
```

# Send and Receive
The artnetProtocol can take an socket or create its own. The behaivior can be seen here:
Case | socket provided | bind option | What you do
-- | -- | -- | --
Normal usage | ❌ | n/a | Create, bind, own socket
Companion shared | ✅ (already bound) | ❌ / undefined | Attach listeners only
Advanced user | ✅ (unbound) | ❌ | Do nothing; user binds
Advanced user | ✅ (unbound) | ✅ | You bind it
Testing / mocks | ✅ | ❌ | No binding

```js
const { jap } = require("./src/jap")
let japArtnet = new jap

// with given socket
let artnetProtocol = japArtnet.createArtNetProtocol({
    socket: socket,
    bind: false,
})

// without given socket
let artnetProtocol = japArtnet.createArtNetProtocol({
    host: "2.0.0.102",
    port: 6454,
})

artnetProtocol.send('artDmx', { address, {net: 0, subNet: 0, universe: 0}, [dmxdata] } )
artnetProtocol.on('artDmx', (data)=>{
    console.log(data)
})
```

