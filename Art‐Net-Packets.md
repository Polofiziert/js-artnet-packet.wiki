# How to use ArtNetPackets and send them

## artPollReply Packet

```js
    const client = dgram.createSocket('udp4');
    const {toBinString, toBinStringPretty, toHexStringPretty} = require('./helper');
    const { PollReplyPacket } = require("./src/packets/pollReplyPacket")
    const {MappedBitfield, FixedString, MappedEnum} = require('./src/packets/schemas/fieldTypeExtention')


    const pollReplyPacket = new PollReplyPacket
    
    console.log(pollReplyPacket)

    let encodedPacket = pollReplyPacket.encode()

    console.log(toHexStringPrtty( encodedPacket, 32 )

    let decodedPacket = pollReplyPacket.decode(encodedPacket)

    console.log(decodedPacket)


    let i = 0;
    let sendInteral = setInterval(() => {
        let buffer = pollReplyPacket.encode() // -> With every decode the NodeReport Counter gets incremented
        client.send(buffer, 6454, 'localhost', (err) => {
            if (err) client.close();
            console.log('--- Message sent ---');
        });
        i++
        i > 1 ? clearInterval(sendInteral) : null
        i > 1 ? client.close() : null
    }, 1000);
```