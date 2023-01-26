### Property Context

- Section:
  - Application:
    - Section path style definition in *.sbss
      ```
      /chapter/title: font-family="NotoSansKR-Bold", font-size=2
      ```
    - Section tag style definition in *.sbss
      ```
      %title: text-decoration="underline"
      ```
    - Section style definition in *.sbml
      ```
      =begin note: font-size=0.8em
      ```
  - Lookup sequence: `section.json` → `common.json`

- Block Object:
  - Application:
     ```
     =object label: ...
     ```
  - Lookup sequence: `objects/label.json` → `core.object.block.json` → `core.object.json` → `core.common.json`

- Inline Object
  - Application:
    ```
    =(object label: ...)=
    ```
  - Lookup sequence: `objects/label.json` → `core.object.inline.json` → `core.object.json` → `core.common.json`

- Text:
  - Application:
    ```
    =[:ruby="あした"|明日]=
    ```
  - Lookup sequence: `core.text.json` → `core.common.json`

- Unknown:
  - Application:
    - Named-style definition in *.sbss
      ```
      #invisible: hidden="yes"
      ```
  - Lookup sequence: Use a combination of all definitions.


### Property Definition File (json)

#### Basic Format

The JSON file should contain a JSON object of a property name and a value specification pair.
```json
{
    "property-name": {
        "values": [
            "default-value",
            "other-value-1",
            "other-value-2"
        ],
        "suggestions": [
            "other-value-1",
            "other-value-2"
        ],
        "value-category": "#category-name",
        "value-pattern": "regexp"
    },
    ...
}
```

- `"values"` lists possible values. Used when verifying a property value's correctness. a.k.a. value validation.
   Also, these values can be used for the auto-completion if `"suggestions"` is missing.
- `"suggestions"` lists values to be visible in the auto-completion suggestion.
- `"value-category"` specifies a category such as `#image-filename`. This can be used for value validation and auto-completion suggestion.
- `"value-pattern"` is used for value validation.
- All the above items are orthogonal. i.e., All can co-exist with all others.
- All the above items are optional. i.e., This is valid.
  ```json
  {
       "property-name": {}
  }
  ```
  In this case, all values are considered to be correct. Also, no auto-completion. This is useful when defining a property with no particular value format.

#### Examples
```json
{
    "display": [                         // Enumerated values
        "none",
        "block",
        "section"
    ],

    "display": {                         // Same as the above
        "values": [
            "none",
            "block",
            "section"
        ]
    },

    "display": {                         // Same as the above except except
        "values": [                      // "section" won't show up in the auto-completion.
            "none",
            "block",
            "section"
        ],
        "suggestions": [
            "none",
            "block"
        ]
    },

    "text-color": "#color",             // e.g., "#fff", "#ee12fe", "rgb(128, 0, 12)", "rgba(12, 34, 56, 0.5)"

    "text-color": {                     // Same as the above
        "value-type": "#color"
    },

    "text-color": {                     // Same as the above except that it has suggestions.
        "value-type": "#color",
        "suggestions": {
            "#ffffff",
            "#888888",
            "#000000"
        }
    },

    "font-family": null,                // this property is prohibited. i.e., shows an error if used

    "filename": "#image-filename",      // A valid filename under the image folder(s)

    "filename": {                       // Same as the above
        "value-category": "#image-filename",
    },

    "width": "#length",                 // e.g., 5em, 20%, 0.2pw

    "font-size": {
        "value-pattern": "((\\d+)?\\.)?\\d+(em)?"
    },

    "text-decoration": {
        "value-pattern": "underline|overline|line\\-through(\\s+(underline|overline|line\\-through))*",
        "suggestions": [
            "underline",
            "overline",
            "line-through"
        ],
    }
}
```