###[0.0.1](https://github.com/philosowaffle/docme/tree/0.0.1)   
    /*
      +[title]: myFunction
      +[description]: this function does some cool things
      +[example]: {
            -[code]: {
                var response = myfunction(testVar);
            }
      }
      +[attribute]:{
            -[subAttribute]: this is a sub attribute of the parent attribute
            -[anothersubAttribute]: another sub attribute
      }
    */

Currently `title` and `example` are reserved attributes that have a predefined meaning.  Title will be the title of the documented item and `example` represents a code snippet(however this implementation is likely to change).  Other than those two attributes, you are free to supply any attribute you like, paired to any content.  It should be noted that with the exception of the `example` attribute, docme only supports 1-tier of nesting.  That is, a parent attribute, i.e. `+[myAttribute]` can contain `{ -[subAttribute]: ..... }` but a `-[subAttribute]` cannot contain `{-[subsubAttribute]}`.