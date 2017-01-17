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

# draft-4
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
      "script": "/* JavaScript code */", //optional
      "advanced-map": <advanced-map-object>
    }

**version string**:

    one of ("2.7","2.8","2.81","2.9","3.0","3.11","3.12","fx","fx2","fx3","fx4","fx5","fx6","fx7","fx8","fx9","fx10","fx11","fx12","fx13","fx14","fx15","fx16","kani","kani2")

In older versions, version string MUST fall back to `"fx16"`.

**script**:

The `script` code should define `userJSCallback` global variable to work.

`<advanced-map-object>`: See [the version 3 map data specification (revision 9901555)](https://github.com/Ryo-9399/mc_canvas/wiki/%E7%AC%AC3%E7%89%88%E3%83%9E%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%82%BF%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95/99015556331d265fb3e0878e59fb2bd79820312d).