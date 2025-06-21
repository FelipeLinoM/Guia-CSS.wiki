## # What is CSS?
CSS is use to style an HTML document,how HTML elements should be displayed on screen, paper, or in other media.

* HTML was NEVER intended to contain tags for formatting a web page!
* HTML was created to describe the content of a web page

To solve this problem, the World Wide Web Consortium (W3C) created CSS. CSS removed the style formatting from the HTML page!

![image](https://github.com/user-attachments/assets/d48cf24c-fa2e-496e-9eb9-e0a41c839a83)

## CSS Selectors
CSS selectors are used to "find" (or select) the HTML elements you want to style.

We can divide CSS selectors into five categories:

Simple selectors (select elements based on name, id, class)
* [Combinator selectors](https://www.w3schools.com/css/css_combinators.asp) (select elements based on a specific relationship between them)
* [Pseudo-class selectors](https://www.w3schools.com/css/css_pseudo_classes.asp) (select elements based on a certain state)
* [Pseudo-elements selectors](https://www.w3schools.com/css/css_pseudo_elements.asp) (select and style a part of an element)
* [Attribute selectors](https://www.w3schools.com/css/css_attribute_selectors.asp) (select elements based on an attribute or attribute value)


## The CSS id Selector
* The id selector uses the id attribute of an HTML element to select a specific element.
* The id of an element is unique within a page
* write a hash (#) character, followed by the id of the element.
* **Note: An id name cannot start with a number!**


## The CSS class Selector
To select elements with a specific class, write a period (.) character, followed by the class name.
Note: A class name cannot start with a number!

## The CSS Universal Selector
* selects all HTML elements on the page.

The CSS rule below will affect every HTML element on the page: 
* {
  text-align: center;
  color: blue;
}


## The CSS rule below will affect every HTML element on the page:
h1,h2,p{}


## Three Ways to Insert CSS
* External CSS - you can change the look of an entire website by changing just one file! Ex: <link rel="stylesheet" href="mystyle.css">

* Internal CSS - May be used if one single HTML page has a unique style. Is defined inside the <style> element, inside the head section.

* Inline CSS - May be used to apply a unique style for a single element.

_****Tip: An inline style loses many of the advantages of a style sheet (by mixing content with presentation). Use this method sparingly.****_



## Cascading Order
* Inline style (inside an HTML element)
* External and internal style sheets (in the head section)
* Browser default
So, an inline style has the highest priority, and will override external and internal styles and browser defaults.


## HTML and CSS Comments
CSS: /* Set text color to red */
HTML: <!-- These paragraphs will be red -->


## CSS Colors
* Color Names
* Background Color
* Text Color
* Border Color

* CSS Color Values: Can also be specified using RGB values, HEX values, HSL values, RGBA values, and HSLA values.

## Background-color
Opacity / Transparency: It can take a value from 0.0 - 1.0. The lower value, the more transparent:

**Note: When using the opacity property to add transparency to the background of an element, all of its child elements inherit the same transparency. This can make the text inside a fully transparent element hard to read.**

div {
  background-color: green;
  opacity: 0.3;
}
div {
  background: rgba(0, 128, 0, 0.3) /* Green background with 30% opacity */
}

## CSS background-image
By default, the image is repeated so it covers the entire element.

body {
  background-image: url("paper.gif");
}
p {
  background-image: url("paper.gif");
}

## CSS background-repeat
By default, the background-image property repeats an image both horizontally and vertically.

body {
  background-image: url("gradient_bg.png");
  background-repeat: repeat-x;
}
**Tip: To repeat an image vertically, set background-repeat: repeat-y;**

### Show the background image only once:
![image](https://github.com/user-attachments/assets/c8cf5cd0-348a-4b3d-bc16-1bd06688a8b2)

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
}

## CSS background-position:
![image](https://github.com/user-attachments/assets/3eda425f-a408-44dd-85d3-a2337813d435)

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
}


## CSS Background Attachment
The background-attachment property specifies whether the background image should scroll or be fixed (will not scroll with the rest of the page):

Specify that the **background image should be fixed:**
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: fixed;
}

The background image **should scroll with the rest of the page:**
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: scroll;
}


## CSS background - Shorthand property:
Use the shorthand property to set the background properties in one declaration:
body {
  background: #ffffff url("img_tree.png") no-repeat right top;
}

When using the **shorthand** property **the order of the property values is:**

* background-color
* background-image
* background-repeat
* background-attachment
* background-position