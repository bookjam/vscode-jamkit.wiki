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


### Property Definition (json)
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

    "filename": "#image-filename",      // a valid filename under the image folder(s)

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