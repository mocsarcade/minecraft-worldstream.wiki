When streaming a world via WebSockets, WorldStream will transmit a JSON object to your client every time a block is changed in the area you're streaming. For instructions on starting a stream and selecting an area, see Streaming via WebSockets.

## Event Format

### Block placed
```js
{
"event": "BLOCK_PLACE",
"type": "17_3",
"position": {"x": 0, "y": 0, "z": 0},
"rotation": {"h": 90, "v": 0},
}
```

### Block broken
```js
{
"event": "BLOCK_BREAK",
"position": {"x": 0, "y": 0, "z": 0},
}
```
We only specify the position of the broken block. Any data about the block is irrelevant in this case.

### Entity placed
```js
{
"event": "ENTITY_PLACE",
"entity": {entity}
}
```
For placed entities, we include everything about the entity. See JSON Output for full documentation of each entity's data.

### Entity removed
```js
{
"event": "ENTITY_BREAK",
"id": 4444,
}
```
When an entity is removed, we send out its unique ID number. This is important because multiple entities can occupy the same space, unlike blocks. So it is important to uniquely identify the entity.