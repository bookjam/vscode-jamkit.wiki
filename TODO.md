- ~Fix the partial completion issue~

- Fix the completion item sorting issue

- SBML inline object property list completion
  ```
  =(object label: text="Hello", line-spacing=1.2em)=
  ```

- ~Property value specification~
  ```
  "prop": {
     // lots of things here
  }
  ```

- Value category completion & validation
  - [ ] `#image-filename`
  - [ ] `#audio-filename`
  - [ ] `#video-filename`
  - [ ] `#length`
  - [ ] `#color`
  - [ ] `#font-size`

- Variable completion/validation

- SBSS if statement diagnostic

- SBML inline style property list completion
  ```
  =[abc: xyz=123|Hello]=
  ```

- Value snippet completion
  ```
  "font": {
    "value-snippet": "${1|bold,normal|} ${2|italic,normal|} #font-size #font-family"
  }
  ``` 

- Property prohibition
  - e.g., `xyz=null`