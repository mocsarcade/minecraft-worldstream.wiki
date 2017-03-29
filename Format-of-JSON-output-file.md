Once WorldStream has been asked to create the JSON file from the world, it generates a file in this format:

     {
        "blocks": [
          {
             "type":"DIRT",
             "position": {"x": 0, "y": 0, "z": 0},
          },
        ]
     }


Each set of curly brackets {} between the square brackets [] represents a single block with its type, position, and any additional metadata (direction, for example).

We currently have a method that opens the '"blocks": [', and then fills it with each block in a given chunk.