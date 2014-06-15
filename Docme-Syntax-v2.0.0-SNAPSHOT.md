####WORK IN PROGRESS

###[2.0.0-SNAPSHOT](https://github.com/philosowaffle/docme/tree)

###Example Syntax
 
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

###Docme Usage

To generate documentation, simply run the following command from the directory where your files are.

    > docme

This will attempt to parse all valid files and generate a folder called `docme_site` containing all the web pages.  You can open the `index.html` in any browser to view your documentation.  You can also specify that docme only parse a particular file or folder using the following commands.

   > docme parse <path/to/file>

   OR

  > docme parse <path/to/directory>

You can also provide your own CSS styling for your documentation with the following command:

   > docme --style myCSSStyle.erb

Below is the default CSS used, you may provide your own CSS using this as a template, but ensure that you save the it as a `.erb` file before giving it to docme.

    #wrapper{
                width: 70%;
                padding-left: 30%;
                font-size:20em;
            }
    #panels-wrapper{
                width: 80%;
                float: left;
                padding-left: 10%;
            }
    #side-panel{
            width: 15%;
            float: left;
            padding-left: 10px;
         }
    pre-scrollable{
            overflow-x: scroll;
            white-space: nowrap;
         }

    p.code{
            border:1px solid #000000;
            overflow-x:scroll;
            white-space: pre;
            font-family:monospace,monospace;
            font-size:1em;
            background-color:#f5f5f5;
            padding:2em;
        }

If at any time you wish to remove the docme pages you can either manually delete the `docme_site` folder or run the following command from a location containing a folder calld `docme_site`.

   > docme clean

    Or

   > docme clean <path/to/where/docme_site_folder/is/located>

NOTE: This will remove ALL files in the `docme_site` directory and the folder itself.

###[Changelog]()