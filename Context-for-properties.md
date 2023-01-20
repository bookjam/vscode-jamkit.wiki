## Property Context

- Unknown:
  - Named-style definition in *.sbss
    ```
    #invisible: hidden="yes"
    ```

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
  - Lookup sequence: `section.json` -> `common.json`
  - Unknown property handling: warning

- Block Object:
  - Application:
     ```
     =object label: ...
     ```
  - Lookup sequence: `object.lable@block.json` -> `object.label.json` -> `object@block.json` -> `object.json` -> `common.json`

- Inline Object
  - Application:
    ```
    =(object label: ...)=
    ```
   - Lookup sequence: `object.lable@inline.json` -> `object.label.json` -> `object@inline.json` -> `object.json` -> `common.json`
