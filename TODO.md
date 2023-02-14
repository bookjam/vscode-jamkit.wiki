- ~*.bon syntax coloring~

- Value category completion & validation
  - [x] `#image-filename`
  - [x] `#audio-filename`
  - [x] `#video-filename`
  - [x] `#length`
  - [x] `#4-sided-length`
  - [x] `#color`
  - [ ] `#4-sided-color` - for `border-color`
  - [x] `#font-size`
  - [x] `#font`
  - [x] `#font-family`
  - [x] `#function`

- ~Variable completion~

- Variable validation

- Do not suggest property names that already appeared.

- ~Expression validation in `#length` value category~

- Specify error message in JSON

- ~Value snippet completion for "short-cut" attributes: `font`, `margin`, ...~
  ```
  "font": {
    "value-snippet": "${1|bold,normal|} ${2|italic,normal|} #font-size #font-family"
  }
  ``` 

- Code navigation
  - [ ] Variable definition
  - [ ] Open imported file in SBML
  - [ ] Open imported file in SBSS

- ~`@import` in json~

- ~object type validation~

- ~image name validation in `=image` & `=(image`~

- ~Fix the partial completion issue~

- ~Fix inline object syntax highlight issue~
  
  <img width="790" alt="Screen Shot 2023-01-27 at 2 00 54 am" src="https://user-images.githubusercontent.com/1925108/214870242-349e125f-4a1e-4267-9124-03155452de94.png">
  
- ~Fix the completion item sorting issue~

- ~Inline object/image completion~

- ~SBML inline object property list completion~
  ```
  =(object label: text="Hello", line-spacing=1.2em)=
  ```

- ~Property value specification~
  ```
  "prop": {
     // lots of things here
  }
  ```

- SBSS if statement diagnostic

- SBML inline style property list completion
  ```
  =[abc: xyz=123|Hello]=
  ```

- Property prohibition
  - e.g., `xyz=null`

- Diagnostics - import file check - exists?, is sbss?, ...

- Code Actions
   - All possible fixes for diagnostics

- Additional syntax highlighting via extension
