# JSON API v1

## World Format
When an entire world is exported (not recommended - see HTTP API for more), the resultant JSON format is as follows.
```
{
"name": "world",
"chunks": [

]
}
```

## Chunk Format
When exporting a single chunk or an area of chunks, the resultant JSON will contain one or more "chunk" section, formatted as follows.
```
{
"position": {"x":0, "z":0},
"blocks": [

],
"entities": [

]
}
```

## Block Data

For each block in a chunk, there will be several block data and metadata values. For a complete list, see below.

## Basic Block (No Metadata)
All blocks will contain at least these values. x, y, and z positional values are **relative to the world origin, not the chunk.""
```
{
"position": {"x":0, "y":0, "Z":0},
"type": "COBBLESTONE",
},
```

## Metadata Values
Certain blocks will have additional data depending on their possible states.

### Variant
`"variant":"BLUE",`  
This value appears on blocks where the same `type` string is used for multiple variants of the same block, such as wool.

### Rotation
`"rotation": {"h":90}`  
`"rotation": {"v":180}`  
`"rotation": {"h":270, "v":0}`  
For blocks that can be oriented in multiple directions. the `rotation` value will have either an h (horizontal) rotation angle, v (vertical) rotation, or both.