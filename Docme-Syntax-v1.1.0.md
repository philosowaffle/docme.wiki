###[1.1.0](https://github.com/philosowaffle/docme/tree/1.1.0)

###NOTE: v1.1.0 introduced a bug when parsing only a single file, upgrade to [1.1.1](https://github.com/philosowaffle/docme/releases/tag/1.1.1) to fix this issue.

###Example
 
    //First Element
    /*
      +[title]: myFunction
      +[description]: a single line description of the function
      +[summary]: {{
            an example of what a multi-line
            piece of content would look like.
      }}
      +[code]: {{
            any code can go here.
            <script>
                 alert("some js code");         
            </script>
      }}
      +[input]: {{
          -[id]: takes a numeric id
          -[fname]: takes a string for the first name
      }}
      +[anchor]: {{
          -[mySecFunc]: #mySecondFunction
          -[anything]: #mustMatchTheTitleOfAnotherElement
          -[funcInAnotherFile]: filename.html#FuncName
      }}
      +[attribute]: content
      +[attribute]: {{
           -[subAttribute]: single line sub content
           -[subAttribute]: sub content
      }}
    */

    //Second Element
    /*
       +[title]: mySecondFunction
       +[description]: the anchor above will link to this element on the page.
    */

###Notes

* A comment section is denoted by `/* */`
* Follow the pattern of `+[attributeName]:` followed by your single line content or `{{` for multi-line content
* Sub-attributes are denoted by `-[subAttributeName]:` inside of a main attribute block, sub-attributes do not support blocked content
* `+[code]` is a reserved word/attribute, it specifies that the following content is multi-line and will be rendered with special code formatting.
* `+[anchor]` is a reserved word/attribute, it specifies what other elements on the page this element relates to.  The `-[subAttribute]` field can be anything you wish, this text will be displayed on the page.  The content of each subattribute must match the content of a `+[title]` attribute in another element in that same file.  If you wish to link to an element in another file, simply add the filename (replace the extension with `.html`) before the element to link to.

###Reserved Words

* `+[title]` -> this attribute defines the header text (or title) for the module and is also used for anchor links
* `+[code]` -> content here will use special code formatting
* `+[anchor]` -> the element it links to MUST have a `+[title]` attribute

###[Changelog](https://github.com/philosowaffle/docme/issues?milestone=3&page=1&state=closed)