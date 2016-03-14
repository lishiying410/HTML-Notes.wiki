**HTML**(Hyper Text Markup Language) is a markup language for describing web documents.

The **basic structure** of HTML code, only the content in body tag will be showed by browser, head part provides information about the documents.

`<!DOCTYPE html>`
  `<html>`
    `<head>`
      `<title>Page Title</title>`
    `</head>`

    `<body>`
      `<h1>My first heading</h1>`
      `<p>My first paragraph</p>`
    `</body>`
  `</html>`


  **HTML attributes**,examples:

   a)link, defines in `<a></a>`, example:` <a href="www.google.com">refer google </a>`

   b)alt, defines alternative text for an image.

   c)src, defines the source of an image.

   d)style, defines style attributes in HTML, format is style="property:value", property is CSS property,value is CSS value.  


  **HTML elements**, examples:

    a) `<br>`, is an empty elements which has no ending tag used for breaking a line.

    b) formatting elements, to defines text format like bold text, emphasized text, marked text, etc. The format is  
     `<p><b>bold text</b></p>`, formatting elements defined in` <p>`.

    c) quote sentence goes in `<q></q>` 


 **HTML comments**, `<!-- comment is here -->`


 **CSS style** in HTML has 3 different ways, refer http://www.w3schools.com/html/html_css.asp
  
     a) Inline, use style attributes in HTML elements.
     b) Internal, use <style> element in HTML <head> section.
     c) External, use one/more external CSS files.  

    class attributes in HTML elements, to define a style for a special type of elements.

**HTML links**, `<a href="www.google.com" target="_blank"> open google</a>`, the **target** attribute defines where to open the linked documents. _blank means open the linked document in a new tab or window, can also be "_self" which is the default one 