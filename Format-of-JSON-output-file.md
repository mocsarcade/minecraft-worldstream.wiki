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
```
{
"position": {"x":0, "z":0},
"blocks": [

],
"entities": [

]
}
```