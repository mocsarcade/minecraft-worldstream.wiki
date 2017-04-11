# JSON API v1
When exporting a chunk, a group of chunks, or an entire world, WorldStream will represent ingame objects using this format. Use this page as a reference for parsing JSON received by your rendering client.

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
```js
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
```js
{
"position": {"x":0, "y":0, "Z":0},
"type": "5_1",
},
```

### Metadata Values
Certain blocks will have additional data depending on their possible states.

#### Directional blocks
```js
"rotation": {"h":0, "v":0},
```  
Blocks which have rotation will have this value added to their JSON. `h` represents horizontal rotation (on the XZ-plane), and `v` represents vertical rotation (on the YZ-plane). Between these two, we can achieve all possible orientations of directional blocks. This includes (but is not limited to) wooden logs, doors, slabs, redstone components, and stairs.

#### Doors
```js
"half": "top",
"hinge": "left",
"open": "false",
```
Doors have three values to describe their state, in addition to rotation. `half` describes whether the door is the top or bottom half of the two-block object that makes up the door. `hinge` describes the side of the door the hinge is on (left or right, relative to a player facing the outward side of the door). `open` represents whether or not the door is open.

#### Beds
```js
"half": "bottom",
```
Beds, like doors, are made up of two blocks, and will have a `half` property to indicate the top (head) half, or the bottom (foot) half.  

#### Signs
```js
"text": ["this", "is", "a", "sign"],
```
Signs have XZ-rotation, as well as four lines of text. WorldStream represents each line of the sign as an element of an array.

#### Torches
```js
"standing": "false",
```
Torches (including redstone torches) will show `standing` as true whenever they are attached to the block below them. Torches also have XZ-rotation to denote the direction of the wall they attach to. Rotation will still be present with standing torches, but is irrelevant.

#### Crops
```js
"growth": 3,
```
Crops will have a `growth` value, which is an integer ranging from 0 to 7 to indicate the number of growth stages progressed through. 0 is newly-planted, up to 7 being fully-grown for wheat, and 3 being fully-grown for every other crop.

## Entity Format

Each entity will be represented as a JSON object using various pieces of data that describe it. All entities have a unique `id` which is sent in order to identify the entity later if someone removes it.  
All entities will have `position` and `rotation` as well. Note that, because entities are not always constrained to a block space, position and rotation values are represented as doubles.  

#### Paintings
```js
{
"id": 1234,
"type": "PAINTING",
"position": {"x": 0, "y": 65.543, "z": 23.024},
"rotation": {"h": 225.53, "v": 0.0},
"art": "DONKEYKONG",
}
```
Paintings will have an `art` value that shows a string representing the picture in-question. These come from enum constants in the Spigot API.  

#### Item Frames
```js
{
"id": 1234,
"type": "ITEMFRAME",
"position": {"x": 0, "y": 65.543, "z": 23.024},
"rotation": {"h": 225.53, "v": 0.0},
"itemtype": "264",
}
```
Item Frames have an `itemtype` value which represents the block or item ID inside the frame.