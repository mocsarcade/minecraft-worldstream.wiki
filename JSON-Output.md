# JSON API v1

## World Format
WorldStream represents a world as follows:
```js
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

## Block Format

WorldStream represents a block in the following format:

### Basic Block (No Metadata)
All blocks will contain at least these values. x, y, and z positional values are **relative to the world origin, not the chunk.**  
`type` is the block's type ID. If the block has a subtype/variant, it will be separated by an underscore. (In the example below, `5_1` represents ID 5 (Wooden planks), variant 1 (Spruce).  
```
{
"position": {"x":0, "y":0, "Z":0},
"type": "5_1",
},
```

### Metadata Values
Certain blocks will have additional data depending on their possible states.

#### Directional blocks
```
"rotation": {"h":0, "v":0},
```  
Blocks which have rotation will have this value added to their JSON. `h` represents horizontal rotation (on the XZ-plane), and `v` represents vertical rotation (on the YZ-plane). Between these two, we can achieve all possible orientations of directional blocks. This includes (but is not limited to) wooden logs, doors, slabs, redstone components, and stairs.

#### Doors
```
"half": "top",
"hinge": "left",
"open": "false",
```
Doors have three values to describe their state, in addition to rotation. `half` describes whether the door is the top or bottom half of the two-block object that makes up the door. `hinge` describes the side of the door the hinge is on (left or right, relative to a player facing the outward side of the door). `open` represents whether or not the door is open.

#### Beds
```
"half": "bottom",
```
Beds, like doors, are made up of two blocks, and will have a `half` property to indicate the top (head) half, or the bottom (foot) half.  

#### Signs
