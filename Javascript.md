**JS String:**
 1. When meeting special characters use backslash escape character to turn special character into string character. Eg, backslash `\'` will result in` '`, `\"` will result in `"`, `\\` will result in `\`.

 2. String can be objects.

`   var x = "John";             `
   `var y = new String("John");`

   `// (x == y) is true because x and y have equal values`
   `// (x === y) is false because x and y have different types (string and object)`

 3. String methods, **all string methods return a new string, they don't modify existing strings**:

    indexOf(), find the index of the **first** occurrence of a specific text in string.

    search(), also search for text in a string like indexOf(), the difference is search() can take regular expression as parameter, and indexOf() can take the 2nd parameter which is the start searching position. 

    lastIndexOf(), find the index of the **last** occurrence of a specific text in a string. 

    For **replacing** string content, replace(contentNeedToBeReplaced, new content)

    For **extracting string parts**, slice(start, end), substring(start, end), substr(start, length).

    For **extracting string characters**, charAt(position) returns the character at specific position, charCodeAt(position) returns the unicode of the character at specific position.

    Convert String to Array, split(separator)

**JS Array:** is Object

   var newArray= [item1,item2,item3,...];

   Convert array to string, array.toString().