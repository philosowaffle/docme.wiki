    /*
      +[title]: myFunction
      +[description]: a single line description of the function
      +[summary]: {
            an example of what a multi-line
            piece of content would look like.
      }
      +[code]: {
            any code can go here.
            <script>
                 alert("some js code");         
            </script>
      }
      +[input]: {
          -[id]: takes a numeric id
          -[fname]: takes a string for the first name
      }
      +[attribute]: content
      +[attribute]: {
           -[subAttribute]: single line sub content
           -[subAttribute]: sub content
      }



    */

* A comment section is denoted by `/* */`
* Follow the pattern of `+[attributeName]:` followed by your single line content or `{` for multi-line content
* Sub-attributes are denoted by `-[subAttributeName]:` inside of a main attribute block, sub-attributes do not support blocked content
* `+[code]` is a reserved word/attribute, it specifies that the following content is multi-line and will be rendered with special code formatting