## Send and receive | Output, Input
Simply send and receive Dmx over Ethernet. Input or Output DMX.

```js
const { jap } = require("./src/jap")
let japArtnet = new jap

let artnetProtocol = japArtnet.createArtNetProtocol({
    host: "2.0.0.102",
    port: 6454,
})

artnetProtocol.send('artDmx', { address, {net: 0, subNet: 0, universe: 0}, [dmxdata] } )
artnetProtocol.on('artDmx', (data)=>{
    console.log(data)
})
```
Sends Art-Net DMX Packets (artDmx) to the given address. If the receiver on the address is assigned to Net, Sub-Net and Universe, it can put out the artDmx as DMX-512 to the Fixtres. (Net, Sub-Net and Universe are part of the bigger Artnet Addressing ontop of the DMX-512 Start address in on universe.)

