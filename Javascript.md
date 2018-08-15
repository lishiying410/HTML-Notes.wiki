JS String:
 1. When meeting special characters use backslash(\) escape character to turn special character into string character. Eg, \' will result in ', \" will result in ", \\ will result in \.

2. String can be objects.
`   var x = "John";             `
   `var y = new String("John");`

   `// (x == y) is true because x and y have equal values`
   `// (x === y) is false because x and y have different types (string and object)`