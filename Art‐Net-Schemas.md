# Example of how to encode and decode packets with an schema. 


## Schema import and data definition
```js

const r = require('restructure');
const {toBinString, toBinStringPretty, toHexStringPretty} = require('./helper');
const {Buffer} = require('node:buffer')
const {MappedBitfield, FixedString, MappedEnum} = require('./src/packets/schemas/fieldTypeExtention')
const {pollReplySchema} = require('./src/packets/schemas/opPollReply')
const dgram = require('node:dgram')
const {ArtNetCodes} = require("./src/codes")
const { PollReplyPacket } = require("./src/packets/pollReplyPacket")


// -----------------------------------

    let PollReplyData = {
        id: "Art-Net\0",
        opCode: 8448,
        ipAddress: [192, 168, 2, 113],
        port: 6454,
        versionInfo: [123, 34],
        netSwitch: 123,
        subSwitch: 123,
        oem: [12, 33],
        ubeaVersion: 123,
        status1: {
            indicator: "normal",
            auth: "network",
            bootMode: "normal",
            isRdm: "no",
            hasUbea: "no",
        },
        estaMan: [123, 122],
        portName: "DMX-Workshop",
        longName: "DMX-Workshop",
        nodeReport: "#0001 [0002] zzzzz...This node Feels very gooood!!!",
        numPorts: 0x0001,
        portTypes1: {
            canOutput: "yes",
            canInput: "no",
            protocol: "artnet",
        },
        portTypes2: {
            canOutput: "yes",
            canInput: "no",
            protocol: "artnet",
        },
        portTypes3: {
            canOutput: "yes",
            canInput: "no",
            protocol: "artnet",
        },
        portTypes4: {
            canOutput: "yes",
            canInput: "no",
            protocol: "artnet",
        },
        goodInput1: {
            dataReceived: "no", 
            dmxTestPackets: "no",
            dmxSip: "no",
            dmxTextPacket: "no",
            isDisabled: "yes",
            errorReceived: "no",
            convertTo: "artnet", 
        },
        goodInput2: {
            dataReceived: "no", 
            dmxTestPackets: "no",
            dmxSip: "no",
            dmxTextPacket: "no",
            isDisabled: "yes",
            errorReceived: "no",
            convertTo: "artnet", 
        },
        goodInput3: {
            dataReceived: "no", 
            dmxTestPackets: "no",
            dmxSip: "no",
            dmxTextPacket: "no",
            isDisabled: "yes",
            errorReceived: "no",
            convertTo: "artnet", 
        },
        goodInput4: {
            dataReceived: "no", 
            dmxTestPackets: "no",
            dmxSip: "no",
            dmxTextPacket: "no",
            isDisabled: "yes",
            errorReceived: "no",
            convertTo: "artnet", 
        },
        goodOutputA1: {
            dataTransmitted: "no", 
            dmxTestPackets: "no",
            dmxSip: "no", 
            dmxTextPacket: "no",
            isMerging: "yes", 
            portFault: "no", 
            mergeMode: "htp", 
            convertFrom: "artnet", 
        },
        goodOutputA2: {
            dataTransmitted: "no", 
            dmxTestPackets: "no",
            dmxSip: "no", 
            dmxTextPacket: "no",
            isMerging: "yes", 
            portFault: "no", 
            mergeMode: "htp", 
            convertFrom: "artnet", 
        },
        goodOutputA3: {
            dataTransmitted: "no", 
            dmxTestPackets: "no",
            dmxSip: "no", 
            dmxTextPacket: "no",
            isMerging: "yes", 
            portFault: "no", 
            mergeMode: "htp", 
            convertFrom: "artnet", 
        },
        goodOutputA4: {
            dataTransmitted: "no", 
            dmxTestPackets: "no",
            dmxSip: "no", 
            dmxTextPacket: "no",
            isMerging: "yes", 
            portFault: "no", 
            mergeMode: "htp", 
            convertFrom: "artnet", 
        },
        swIn1: 0,
        swIn2: 0,
        swIn3: 0,
        swIn4: 0,
        swOut1: 0,
        swOut2: 0,
        swOut3: 0,
        swOut4: 0,
        acnPriority: 0,
        swMacro: ({
            macro1: "off", 
            macro2: "off", 
            macro3: "off", 
            macro4: "off", 
            macro5: "off", 
            macro6: "off", 
            macro7: "off", 
            macro8: "off", 
        }),
        swRemote: ({
            remote1: "off", 
            remote2: "off", 
            remote3: "off", 
            remote4: "off", 
            remote5: "off", 
            remote6: "off", 
            remote7: "off", 
            remote8: "off", 
        }),        
        style: "stController",
        macAddress: [0xe6, 0x00, 0x8e, 0xe6, 0xd3, 0x74],
        bindIp: [192, 168, 2, 113],
        bindIndex: 1,
        status2: {
            rdmArtAddr: "no",
            outputStyleArtAddr: "yes", 
            squawking: "yes", 
            artAndAcn: "yes", 
            portAddrs: "bit15", 
            canDhcp: "yes", 
            configureIp: "dhcp", 
            webFig: "no", 
        },
        goodOutputB1: {
            rdm: "on",
            outputStyle: "continuos",
            discovery: "on",
            backgroundDiscovery: "on",
        },
        goodOutputB2: {
            rdm: "on",
            outputStyle: "continuos",
            discovery: "on",
            backgroundDiscovery: "on",
        },
        goodOutputB3: {
            rdm: "on",
            outputStyle: "continuos",
            discovery: "on",
            backgroundDiscovery: "on",
        },
        goodOutputB4: {
            rdm: "on",
            outputStyle: "continuos",
            discovery: "on",
            backgroundDiscovery: "on",
        },
        status3: {
            failsafeState: "hold", 
            failsafeProgramable: "yes", 
            supportLlrp: "no", 
            portDirectionSwitch: "no",
            canRdmNet: "no",
            canBackgroundQueue: "no",
            canDisableBckQueue: "no",
        },
        defaultRespUid: [234, 234, 234, 234, 22, 22],
        userData: [23, 233],
        refreshRate: 0x002c,
        bckQueuePolicy: MappedEnum({
            statusNone: 0x00,
            statusAdvisory: 0x01,
            statusWarning: 0x02,
            statusError: 0x03,
            disabled: 0x04,
            manufacturer1: 0x05,
            manufacturer2: 0x06,
            manufacturer3: 0x07,
            manufacturer4: 0x08,
            manufacturer5: 0x09,
            manufacturer6: 0x0a,
            manufacturer7: 0x0b,
        }),
    }

 ```
## Encoding / Decoding
```js
    console.log('Not Parsed:', PollReplyData); 
    const buffer = pollReplySchema.toBuffer(PollReplyData);

    console.log("----------------")

    console.log(toBinStringPretty(buffer, 64)); 
    console.log(toHexStringPretty(buffer, 32)); 

    // Actual Size is written from toHexStrinPretty() after encoding. Both Actual and calculated should be the same!
    console.log("Calculated Size: " + pollReplySchema.size())

    console.log("----------------")

    // 4. PARSE (Decode)
    const parsed = pollReplySchema.fromBuffer(buffer);
    console.log('Parsed:', parsed);

    console.log("----------------")
    
```
### Output should read somthing like this

```
Not Parsed: [object]
----------------
01000001 01110010 01110100 00101101 01001110 01100101 01110100 00000000 
00000000 00100001 11000000 10101000 00000010 01110001 00110110 00011001 
01111011 00100010 01111011 01111011 00001100 00100001 01111011 11100000 
01111011 01111010 01000100 01001101 01011000 00101101 01010111 01101111 
01110010 01101011 01110011 01101000 01101111 01110000 00000000 00000000 
00000000 00000000 00000000 00000000 01000100 01001101 01011000 00101101 
01010111 01101111 01110010 01101011 01110011 01101000 01101111 01110000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00100011 00110000 00110000 00110000 
00110001 00100000 01011011 00110000 00110000 00110000 00110010 01011101 
00100000 01111010 01111010 01111010 01111010 01111010 00101110 00101110 
00101110 01010100 01101000 01101001 01110011 00100000 01101110 01101111 
01100100 01100101 00100000 01000110 01100101 01100101 01101100 01110011 
00100000 01110110 01100101 01110010 01111001 00100000 01100111 01101111 
01101111 01101111 01101111 01100100 00100001 00100001 00100001 00000000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00000000 00000001 10000101 10000101 
10000101 10000101 00001000 00001000 00001000 00001000 00001000 00001000 
00001000 00001000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000001 11100110 00000000 10001110 11100110 11010011 01110100 11000000 
10101000 00000010 01110001 00000001 01111110 01100000 01100000 01100000 
01100000 00100000 11101010 11101010 11101010 11101010 00010110 00010110 
00010111 11101001 00000000 00101100 00000000 00000000 00000000 00000000 
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 
00000000 
Bytes: 241
41 72 74 2d 4e 65 74 00    21 c0 a8 27 13 61 97 b2    
27 b7 bc 21 7b e0 7b 7a    44 4d 58 2d 57 6f 72 6b    
73 68 6f 70 00 00 00 44    4d 58 2d 57 6f 72 6b 73    
68 6f 70 00 00 00 00 00    00 00 00 00 00 00 00 00    
00 00 00 00 00 00 00 00    00 00 00 00 00 23 30 30    
30 31 20 5b 30 30 30 32    5d 20 7a 7a 7a 7a 7a 2e    
2e 2e 54 68 69 73 20 6e    6f 64 65 20 46 65 65 6c    
73 20 76 65 72 79 20 67    6f 6f 6f 6f 64 21 21 21    
00 00 00 00 00 00 00 18    58 58 58 58 88 88 88 80    
00 00 00 00 00 00 01 e6    08 ee 6d 37 4c 0a 82 71    
17 e6 06 06 06 02 0e ae    ae ae a1 61 61 7e 90 2c    
00 00 00 00 00 00 0
Bytes: 241
Calculated Size: 241
----------------
Parsed: [object]
```


## Sending encoded Schemas with dgram on UDP
See with wireshark whats going on, filter: artnet
```js

    const client = dgram.createSocket('udp4');
    let i = 0;
    let sendInteral = setInterval(() => {
        client.send(buffer, 6454, 'localhost', (err) => {
            if (err) client.close();
            console.log('PollReplyPackage sent');
        });
        i++
        i > 10 ? clearInterval(sendInteral) : null
        i > 10 ? client.close() : null
    }, 1000);
    
    console.log("----------------")

```