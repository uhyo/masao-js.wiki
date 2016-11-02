# draft-1
    {
      "masao-json-format-version":"draft-1",
      "metadata": { //optional
        "title": "Title of the game represented by this object", //optional
        "author": "Name of the author of this game", //optional
        "editor": "Name of Masao Editor that generated this object" //optional
      },
      "params": {
        "param1-name": "param1-value",
        "param2-name": "param2-value",
        ...
      }
    }

# draft-2
    {
      "masao-json-format-version":"draft-2",
      "version": "2.8", //version string
      "metadata": { //optional
        "title": "Title of the game represented by this object", //optional
        "author": "Name of the author of this game", //optional
        "editor": "Name of Masao Editor that generated this object" //optional
      },
      "params": {
        "param1-name": "param1-value",
        "param2-name": "param2-value",
        ...
      }
    }

version string: one of `"2.7","2.8","2.81","2.9","3.0","3.11","3.12","fx","fx2","fx3","fx4","fx5","fx6","fx7","fx8","fx9","fx10","fx11","fx12","fx13","fx14","fx15","fx16","kani","kani2"`.
In older versions, version string MUST fall back to `"fx16"`.

## changelog
- add version support

# draft-3
    {
      "masao-json-format-version":"draft-3",
      "version": "2.8", //version string
      "metadata": { //optional
        "title": "Title of the game represented by this object", //optional
        "author": "Name of the author of this game", //optional
        "editor": "Name of Masao Editor that generated this object" //optional
      },
      "params": {
        "param1-name": "param1-value",
        "param2-name": "param2-value",
        ...
      },
      "script": "/* JavaScript code */" //optional
    }

version string: one of `"2.7","2.8","2.81","2.9","3.0","3.11","3.12","fx","fx2","fx3","fx4","fx5","fx6","fx7","fx8","fx9","fx10","fx11","fx12","fx13","fx14","fx15","fx16","kani","kani2"`.
In older versions, version string MUST fall back to `"fx16"`.

The `script` code should define `userJSCallback` global variable to work.

## changelog
- add script support

# draft-4 (editing)
    {
      "masao-json-format-version":"draft-4",
      "version": "2.8", //version string
      "metadata": { //optional
        "title": "Title of the game represented by this object", //optional
        "author": "Name of the author of this game", //optional
        "editor": "Name of Masao Editor that generated this object" //optional
      },
      "params": {
        "param1-name": "param1-value",
        "param2-name": "param2-value",
        ...
      },
      "map": {
        "size": {
          "x": 180,
          "y": 30
        },
        "data": [
          <layer-object>,
          ...
        ]
      },
      "script": "/* JavaScript code */" //optional
    }

**version string**:

    one of ("2.7","2.8","2.81","2.9","3.0","3.11","3.12","fx","fx2","fx3","fx4","fx5","fx6","fx7","fx8","fx9","fx10","fx11","fx12","fx13","fx14","fx15","fx16","kani","kani2")

In older versions, version string MUST fall back to `"fx16"`.

`<layer-object>`:

    {
      "id": "main", // id of this layer (optional)
      "z": 0, // z-index number
      "stage": 1, // stage number.
      "type": "mapchip", // layer type. "mapchip" or "image"
      "image": "mapchip.gif", // image file used for this layer.
      "map": [
        [0, 0, 0, 0, 20, 20, 20, ...],
        ...
      ]
    }

The `z` value is an integer. If it is `0`, then this layer is a *main layer*; otherwise it is a *background layer*.

`stage` is stage number(s) that this layer applies. Integer or Array of integer.

`type` is `"mapchip"` or `"image`". When it is `"mapchip"`, the layer is a *mapchip layer*, defined by chips located at each position of the map. When it is `"image`", the layer is an *image layer*.

`image` is a file path. When `type == "mapchip"`, indicated file is used as a mapchip image. When `type == "image"`, used as a background image.

`map` can only exist when `type == "mapchip"`. An array of arrays of integer.

**script**:

The `script` code should define `userJSCallback` global variable to work.