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
  - Lookup sequence: `object.lable@block.json` → `object.label.json` → `object@block.json` → `object.json` → `common.json`

- Inline Object
  - Application:
    ```
    =(object label: ...)=
    ```
   - Lookup sequence: `object.lable@inline.json` → `object.label.json` → `object@inline.json` → `object.json` → `common.json`

- Text:
  - Application:
    ```
    =[abc:prop=value|text]=
    ```
  - Lookup sequence: `text.json` → `common.json`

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
    "display":     [ "none", "block" ],  // Enumerated values
    "text-color":  "#color",             // #fff, #ee12fe, rgb(128, 0, 12), rgba(12, 34, 56, 0.5)
    "font-family": null,                 // this property is prohibited. i.e., shows an error if used
    "font-size":   "#font-size",         // 1, 2, 1.2em
    "filename":    "#image-filename",    // a valid image filename (i.e., exists in ~/Images and etc.)
    "width":       "#length",            // e.g., 5em, 20%, 0.2pw

    "text-decoration": {
        "value-pattern": "underline|overline|line\\-through", // RegExp
        "suggestions": [
            "underline",
            "overline",
            "line-through"
        ],
    },

    "text-decoration": {
        "values": [
            "underline",
            "overline",
            "line-through"
        ],
        "suggestions": [
            "underline",
            "overline",
            "line-through"
        ],
    }
}
```