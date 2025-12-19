# How to use the extention functions for Restructure
Sadly restructure doesnt have functions for the datastructur found in the ArtNet Spec, or i was to dumb to find them...

So extentions for fieldtypes where needed! 

```js
const {MappedBitfield, FixedString, MappedEnum} = require('./src/packets/schemas/fieldTypeExtention')
const {pollReplySchema} = require('./src/packets/schemas/opPollReply')

let mapBitfield = MappedBitfield({
        indicator: { 
            bits: [6, 2], 
            map: { unknown: 0, locate: 1, mute: 2, normal: 3 } 
        },
        auth: { 
            bits: [4, 2], 
            map: { unknown: 0, front_panel: 1, network: 2 } 
        },
        bootMode: {
            bits: [2, 1], 
            map: { normal: 0, other: 1 } 
        },
        isRdm: {
            bits: [1, 1], 
            map: { no: 0, yes: 1 } 
        },
        hasUbea: {
            bits: [0, 1], 
            map: { no: 0, yes: 1 } 
        },
    })

    let testData = {
            indicator: "locate",
            auth: "front_panel",
            bootMode: "other",
            isRdm: "yes",
            hasUbea: "yes",
    }

    const buf = Buffer.alloc(1)

    console.log(mapBitfield)
    console.log(mapBitfield.size())
    mapBitfield.encode(buf, testData)
    console.log(toBinString(buf))

    console.log("-------------------------")
    
    
    let mapEnum = MappedEnum({
        "control": 8,
        "node": 7,
        "unk": 234,
    })
    
    const mapEnumBuf = Buffer.alloc(1)
    
    console.log(mapEnum)
    console.log(mapEnum.size())
    mapEnum.encode(mapEnumBuf, "unk")
    console.log(toBinString(mapEnumBuf))
    let string = mapEnum.decode(mapEnumBuf)
    console.log(JSON.stringify(string))
    console.log(string.length)
    

```