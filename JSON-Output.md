# JSON API v1

## World Format
WorldStream represents a world as follows:
```
{
"name": "world",
"chunks": [
    {chunk}, {chunk}, ...
]
}
```

## Chunk Format
WorldStream represents a chunk as follows:
```
{
"position": {"x":0, "z":0},
"blocks": [
    {block}, {block}, ...
],
"entities": [
    {entity}, {entity}, ...
]
}
```

## Block Data

WorldStream represents a block in the following format:

## Basic Block (No Metadata)
All blocks will contain at least these values. x, y, and z positional values are **relative to the world origin, not the chunk.""
`type` is the block's type ID. If the block has a subtype/variant, it will be separated by an underscore. (In the example below, `5_1` represents ID 5 (Wooden planks), variant 1 (Spruce).  
```
{
"position": {"x":0, "y":0, "Z":0},
"type": "5_1",
},
```

## Metadata Values
Certain blocks will have additional data depending on their possible states.

