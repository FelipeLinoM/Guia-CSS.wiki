✅ Resumo dos pilares essenciais do CSS
🧱 Box Model

🧭 Display + Position + Z-index

🔁 Fluxo do layout (normal, float, flex, grid)

⚖️ Especificidade e cascata

📱 Responsividade

🧬 Herança e escopo

🧩 Componentização moderna

✨ Efeitos e transições (opcional, depois)

## Content
The layout in this section, often depends on the target users. The most common layout is one (or combining them) of the following:

1-column (often used for mobile browsers)
2-column (often used for tablets and laptops)
3-column layout (only used for desktops)

![image](https://github.com/user-attachments/assets/980fdde8-7016-47ca-a8fe-d5782cd7f27e)

![image](https://github.com/user-attachments/assets/e2778c44-2f0a-4eec-abd3-f3661e93c146)

* Tip: To create a 2-column layout, change the width to 50%. To create a 4-column layout, use 25%, etc.

* Tip: Do you wonder how the @media rule works? [Read more about it in our CSS Media Queries chapter](https://www.w3schools.com/css/css3_mediaqueries.asp).

* Tip: A more modern way of creating column layouts, is to use CSS Flexbox. However, it is not supported in Internet Explorer 10 and earlier versions. If you require IE6-10 support, use floats (as shown above).


## Unequal Columns

![image](https://github.com/user-attachments/assets/3e191d53-c909-4cff-a877-439232870e3c)


![image](https://github.com/user-attachments/assets/cd239402-63ff-4258-86dc-fbcc26936d71)


## CSS Units
https://www.w3schools.com/css/css_units.asp

## Absolute Lengths

* The absolute length units are fixed and a length expressed in any of these will appear as exactly that size.

* Absolute length units are not recommended for use on screen, because screen sizes vary so much. However, they can be used if the output medium is known, such as for print layout.

![image](https://github.com/user-attachments/assets/c3819028-21bd-4249-b7fc-6fcc3e6cb90c)

* Pixels (px) are relative to the viewing device. For low-dpi devices, 1px is one device pixel (dot) of the display. For printers and high resolution screens 1px implies multiple device pixels.

## Relative Lengths
Relative length units specify a length relative to another length property. Relative length units scale better between different rendering mediums.

![image](https://github.com/user-attachments/assets/8240e7e1-a126-4a74-8c5b-d7c2ce937c82)


## What is Specificity?
If there are two or more CSS rules that point to the same element, the selector with the highest specificity will "win", and its style declaration will be applied to that HTML element.

## Specificity Hierarchy

![image](https://github.com/user-attachments/assets/59f5f894-2fdc-4710-8608-42eb75519ae7)

ID selectors have a higher specificity than attribute selectors - Look at the following three code lines:

![image](https://github.com/user-attachments/assets/ac61b9aa-e332-4ab1-86f2-9e6f60c7a66b)

![image](https://github.com/user-attachments/assets/01d1eb05-1866-46a2-93ed-f0882a9ecde7)

the first rule is more specific than the other two, and will therefore be applied.

Contextual selectors are more specific than a single element selector - The embedded style sheet is closer to the element to be styled. So in the following situation

![image](https://github.com/user-attachments/assets/d495e95a-db2c-46ac-a84e-62ddb74c21ce)


## What is !important?
In fact, if you use the !important rule, it will override ALL previous styling rules for that specific property on that element!

![image](https://github.com/user-attachments/assets/6839cafb-e24b-497d-a996-540add933cbc)

![image](https://github.com/user-attachments/assets/751486ee-ef28-4608-9edc-cdec2cd3a0e9)

The only way to override an !important rule is to include another !important rule on a declaration with the same (or higher) specificity in the source code - and here the problem starts! This makes the CSS code confusing and the debugging will be hard, especially if you have a large style sheet!

![image](https://github.com/user-attachments/assets/b39a5f6e-de48-401b-aa40-a5c9da2fdb9f)

![image](https://github.com/user-attachments/assets/b27a4cb8-4380-4ddb-b2cb-b642cd54e15a)

## Maybe One or Two Fair Uses of !important

One way to use !important is if you have to override a style that cannot be overridden in any other way. This could be if you are working on a Content Management System (CMS) and cannot edit the CSS code. Then you can set some custom styles to override some of the CMS styles.

Another way to use !important is: Assume you want a special look for all buttons on a page. Here, buttons are styled with a gray background color, white text, and some padding and border:

To "force" all buttons to have the same look, no matter what, we can add the !important rule to the properties of the button, like this:

![image](https://github.com/user-attachments/assets/268bbf0f-ede7-4f71-a010-e22e8ede21f1)


## # What is CSS?
CSS is use to style an HTML document,how HTML elements should be displayed on screen, paper, or in other media.

* HTML was NEVER intended to contain tags for formatting a web page!
* HTML was created to describe the content of a web page

To solve this problem, the World Wide Web Consortium (W3C) created CSS. CSS removed the style formatting from the HTML page!

![image](https://github.com/user-attachments/assets/d48cf24c-fa2e-496e-9eb9-e0a41c839a83)

Tip: The em and rem units are practical in creating perfectly scalable layout!
* Viewport = the browser window size. If the viewport is 50cm wide, 1vw = 0.5cm.

## The CSS Box Model
The CSS box model is essentially a box that wraps around every HTML element. It consists of: content, padding, borders and margins. 
![image](https://github.com/user-attachments/assets/965256d8-73a5-4e91-9e69-1625eebe7ae3)

* Content - The content of the box, where text and images appear
* Padding - Clears an area around the content. The padding is transparent
* Border - A border that goes around the padding and content
* Margin - Clears an area outside the border. The margin is transparent
The box model allows us to add a border around elements, and to define space between elements. 

Ex:

![image](https://github.com/user-attachments/assets/5f3d1e25-8088-42dd-b1f9-ce807f2418a1)

* To set the width and height of an element correctly in all browsers, you need to know how the box model works.

* When you set the width and height properties of an element with CSS, you just set the width and height of the content area. To calculate the total width and height of an element, you must also include the padding and borders.
![image](https://github.com/user-attachments/assets/85b81ec5-26a9-4f30-a6fc-cb4451c8d22c)

![image](https://github.com/user-attachments/assets/de2e21f3-9402-4e86-bef8-f521a8d3720d)

![image](https://github.com/user-attachments/assets/54866be8-32dc-4190-9231-0a501e9c065b)

## CSS Outline
An outline is a line drawn outside the element's border.

![image](https://github.com/user-attachments/assets/a2071799-098f-4b9c-87f7-7f6cc3d469d2)

Element stand-out:

![image](https://github.com/user-attachments/assets/3253eb3e-3931-4c47-a5ac-37f2b1e2f073)

Properties:
* outline-style
* outline-color
* outline-width
* outline-offset
* outline

**_Note:** Outline differs from Unlike border, the outline is drawn outside the element's border, and may overlap other content. Also, the outline is NOT a part of the element's dimensions; the element's total width and height is not affected by the width of the outline._

EX:
p.dotted {outline-style: dotted;}
p.dashed {outline-style: dashed;}
p.solid {outline-style: solid;}
p.double {outline-style: double;}
p.groove {outline-style: groove;}
p.ridge {outline-style: ridge;}
p.inset {outline-style: inset;}
p.outset {outline-style: outset;}

![image](https://github.com/user-attachments/assets/d62ba5ca-1cec-4fd0-8e52-3b2b60e6016f)

## CSS Outline Width
* thin (typically 1px)
* medium (typically 3px)
* thick (typically 5px)
* A specific size (in px, pt, cm, em, etc)

![image](https://github.com/user-attachments/assets/c2564c19-3ab2-4df7-84bb-9d7ae6379d37)

EX code:
p.ex1 {
  border: 1px solid black;
  outline-style: solid;
  outline-color: red;
  outline-width: thin;
}

p.ex2 {
  border: 1px solid black;
  outline-style: solid;
  outline-color: red;
  outline-width: medium;
}

p.ex3 {
  border: 1px solid black;
  outline-style: solid;
  outline-color: red;
  outline-width: thick;
}

p.ex4 {
  border: 1px solid black;
  outline-style: solid;
  outline-color: red;
  outline-width: 4px;
}

## CSS Outline Shorthand
* outline-width
* outline-style (required)
* outline-color

![image](https://github.com/user-attachments/assets/4886ebea-c995-4ca7-a215-d71a57f7f087)

## CSS Outline Offset
The outline-offset property adds space between an outline and the edge/border of an element. The space between an element and its outline is transparent.

![image](https://github.com/user-attachments/assets/eaf8a3dc-ff50-486d-bf3b-e6e6887ec09a)

![image](https://github.com/user-attachments/assets/c0d4fc25-e583-4a21-a17a-5836417f317f)

![image](https://github.com/user-attachments/assets/407369f9-e85a-4fa6-99cd-205289b2805b)


## CSS Layout - The display Property
* is used to specify how an element is shown on a web page.
* The default display value for most elements is block or inline.
* The display property is used to change the default display behavior of HTML elements.

## Block-level Elements
A block-level element ALWAYS starts on a new line and takes up the full width available  (stretches out to the left and right as far as it can).

![image](https://github.com/user-attachments/assets/3b2b12c8-1905-4c87-8a6e-45635d5e73a5)

![image](https://github.com/user-attachments/assets/4e10294b-95a3-4db2-a1e2-868ca1893b8d)

## Inline Elements
An inline element DOES NOT start on a new line and only takes up as much width as necessary.

![image](https://github.com/user-attachments/assets/39dd7af6-0e0c-44bc-b430-780d6028a4d4)

![image](https://github.com/user-attachments/assets/70b2877d-11a2-4f7b-9fbc-883beec068e5)


## The display Property Values
https://www.w3schools.com/css/css_display_visibility.asp

## Override The Default Display Value
A common example is making inline <li> elements for horizontal menus:
li {
  display: inline;
}

**"A propriedade display muda apenas a forma como o elemento é exibido, mas não muda o tipo original dele. Por isso, um elemento originalmente inline (como um <span>) mesmo com display: block, ainda não pode conter blocos como <div> dentro dele."**

* Mesmo que você use display: block em um elemento inline, como <span>, o navegador ainda trata ele como um inline por dentro, ou seja:

* Ele não aceita elementos block dentro dele, como div, section, etc 

* Isso pode causar erros de validação ou até quebrar o layout em alguns navegadores.

Um span com display: block não vira um div.

## Hide an Element - display:none or visibility:hidden?
h1.hidden {
  display: none;
}

h1.hidden {
  visibility: hidden;
}

### visibility:hidden; also hides an element.
However, the element **will still take up the same space as before**. The element will be hidden, but still affect the layout:


## CSS Layout - The position Property
There are five different position values:

* static
* relative
* fixed
* absolute
* sticky

## position: static;
Elements are then positioned using the top, bottom, left, and right properties. However, _these properties will not work unless the position property is set first_.

* HTML elements are positioned static by default.

* Static positioned elements are not affected by the top, bottom, left, and right properties.

* An element with position: static; is not positioned in any special way; it is always positioned according to the normal flow of the page


## position: relative;
*  is positioned relative to its normal position.

* Setting the top, right, bottom, and left properties of a relatively-positioned element will cause it to be adjusted away from its normal position. Other content will not be adjusted to fit into any gap left by the element.


## position: fixed;
* An element with position: fixed; is positioned relative to the viewport, which means it always stays in the same place even if the page is scrolled. 

* The top, right, bottom, and left properties are used to position the element.

* A fixed element does not leave a gap in the page where it would normally have been located.
div.fixed {
  position: fixed;
  bottom: 0;
  right: 0;
  width: 300px;
  border: 3px solid #73AD21;
}

## position: absolute;
* An element with position: absolute; is positioned relative to the nearest positioned ancestor (instead of positioned relative to the viewport, like fixed).

* However; if an absolute positioned element has no positioned ancestors, it uses the document body, and moves along with page scrolling.

* Note: Absolute positioned elements are removed from the normal flow, and can overlap elements.

![image](https://github.com/user-attachments/assets/562d7d1f-f8e3-4a99-a0d1-ccc8df34d627)

## position: sticky;
* An element with position: sticky; is positioned based on the user's scroll position.

* A sticky element toggles between relative and fixed, depending on the scroll position. It is positioned relative until a given offset position is met in the viewport - then it "sticks" in place (like position:fixed).

![image](https://github.com/user-attachments/assets/7d36fcd8-dc68-4177-b149-fe0b630bf959)

![image](https://github.com/user-attachments/assets/0473bc6e-57fc-4401-b2a6-4ee79fdb613e)

### Note: You must specify at least one of top, right, bottom or left for sticky positioning to work.

## The z-index property specifies the stack order of an element.

* (which element should be placed in front of, or behind, the others).
* An element can have a positive or negative stack order:

**Note: z-index only works on [positioned elements](position: absolute, position: relative, position: fixed, or position: sticky) and [flex items] (elements that are direct children of display: flex elements).**


## The CSS overflow property controls what happens to content that is too big to fit into an area.
The overflow property has the following values:

* visible - Default. The overflow is not clipped. The content renders outside the element's box
* hidden - The overflow is clipped, and the rest of the content will be invisible
* scroll - The overflow is clipped, and a scrollbar is added to see the rest of the content
* auto - Similar to scroll, but it adds scrollbars only when necessary

**Note:** The **overflow property only works for block elements with a specified height.**
**Note:** In OS X Lion (on Mac), scrollbars are hidden by default and only shown when being used (even though "overflow:scroll" is set).

div {
  width: 200px;
  height: 65px;
  background-color: coral;
  overflow: visible;
}


![image](https://github.com/user-attachments/assets/d18f9c08-bbba-4cb6-a838-10293f67c589)


overflow: hidden;


![image](https://github.com/user-attachments/assets/6b1e5d3d-7ff9-43d0-aa0e-cdea7cc7d5ac)

![image](https://github.com/user-attachments/assets/b028f8a5-263c-4bcc-911d-75c781cebbc4)

![image](https://github.com/user-attachments/assets/7ff09622-d63c-41bc-89db-df81f029b32f)


div {
  overflow-x: hidden; /* Hide horizontal scrollbar */
  overflow-y: scroll; /* Add vertical scrollbar */
}

![image](https://github.com/user-attachments/assets/b8b7bad8-3ce8-427c-98f2-11c3ff94de37)


## CSS Layout - float and clear

* left - The element floats to the left of its container
* right - The element floats to the right of its container
* none - The element does not float (will be displayed just where it occurs in the text). This is default
* inherit - The element inherits the float value of its parent

![image](https://github.com/user-attachments/assets/7bd3b2a0-de12-48d1-8e0a-c81439fb5146)

![image](https://github.com/user-attachments/assets/21a9af61-fbbe-4428-acd8-ea373a74b5c7)

![image](https://github.com/user-attachments/assets/6887573a-234a-4aa8-ba63-ec3edde81d65)

## clear and clearfix
The clear property specifies what should happen with the element that is next to a floating element.

* none - The element is not pushed below left or right floated elements. This is default
* left - The element is pushed below left floated elements
* right - The element is pushed below right floated elements
* both - The element is pushed below both left and right floated elements
* inherit - The element inherits the clear value from its parent

## The clearfix Hack
If a floated element is taller than the containing element, it will "overflow" outside of its container. We can then add a clearfix hack to solve this problem:

![image](https://github.com/user-attachments/assets/84b8b7a5-93aa-43e8-96d3-25c852d0b8b9)

![image](https://github.com/user-attachments/assets/8be9851d-8e59-4b27-8844-492b09faa12d)

![image](https://github.com/user-attachments/assets/591f74d0-0e26-420f-9e58-6cf32aba181f)

**The overflow: **auto clearfix works well as long as you are able to keep control of your margins and padding (else you might see scrollbars). The new, modern clearfix hack however, is safer to use, and the following code is used for most webpages:

![image](https://github.com/user-attachments/assets/975b795c-52bb-48af-a71c-e4ac4f6ccc7a)

## What is box-sizing?

You can easily create three floating boxes side by side. However, when you add something that enlarges the width of each box (e.g. padding or borders), the box will break. The box-sizing property allows us to include the padding and border in the box's total width (and height), making sure that the padding stays inside of the box and that it does not break.

![image](https://github.com/user-attachments/assets/27badc3d-bd8b-45a5-bee9-226b5836d09a)

Equal Height Boxes
![image](https://github.com/user-attachments/assets/aa48f262-c900-43e2-806b-ffbceba2caf6)

However, this is not very flexible. It is ok if you can guarantee that the boxes will always have the same amount of content in them. But many times, the content is not the same. If you try the example above on a mobile phone, you will see that the second box's content will be displayed outside of the box. This is where CSS3 Flexbox comes in handy - as it can automatically stretch boxes to be as long as the longest box:

![image](https://github.com/user-attachments/assets/9a0bcbf6-3617-4779-ba7a-d1a347bdb88c)


## The display: inline-block Value
Compared to display: inline, the major difference is that display: inline-block allows to set a width and height on the element.

Compared to display: block, the major difference is that display: inline-block does not add a line-break after the element, so the element can sit next to other elements.

![image](https://github.com/user-attachments/assets/56abe5cf-b96a-45ff-ae48-09ffce52bc79)

![image](https://github.com/user-attachments/assets/e14d750b-ce54-4efc-8e88-d2f10d35f458)


## Horizontal & Vertical Align

![image](https://github.com/user-attachments/assets/495988c5-72f5-4501-84ab-8d81cacad1e0)

**Note: Center aligning has no effect if the width property is not set (or set to 100%).**

### Center Align Text
To just center the text inside an element, use text-align: center;

## Center an Image
To center an image, set left and right margin to auto and make it into a block element:

![image](https://github.com/user-attachments/assets/d9645166-bbd9-4a0a-a885-27030d398d22)

❌ Não, elementos inline não podem ser centralizados com margin: auto,
porque margin: auto só funciona com elementos que aceitam width — e elementos inline não aceitam width nem margin-top/bottom.


## Center Vertically - Using padding
There are many ways to center an element vertically in CSS. A simple solution is to use top and bottom padding:

![image](https://github.com/user-attachments/assets/b47c707e-d72a-4546-80ca-eda13a07c821)

![image](https://github.com/user-attachments/assets/a0b9b68c-ac99-4d1f-b785-de9f4ccfb887)

![image](https://github.com/user-attachments/assets/00f825ae-45d6-4fd9-83ad-896c4eb2f3ad)

### To center both vertically and horizontally, use padding and text-align: center:

![image](https://github.com/user-attachments/assets/6878b05d-65e1-4421-84b8-c9ea6e0e7412)

## Center Vertically - Using line-height
Another trick is to use the line-height property with a value that is equal to the height property:
![image](https://github.com/user-attachments/assets/f8adea87-ea84-481a-b22b-aa9b17903a89)

## Center Vertically - Using Flexbox

.center {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 200px;
  border: 3px solid green;
}


## center Vertically - Using position & transform

![image](https://github.com/user-attachments/assets/67fbaace-35b7-489e-bdda-0dcb8d1e606f)

![image](https://github.com/user-attachments/assets/336bc2fe-7fc1-4da5-bdf0-cdc55384e9b2)


## CSS Fonts
In CSS there are five generic font families:
* Serif fonts have a small stroke at the edges of each letter. They create a sense of formality and elegance.
* Sans-serif fonts have clean lines (no small strokes attached). They create a modern and minimalistic look.
* Monospace fonts - here all the letters have the same fixed width. They create a mechanical look. 
* Cursive fonts imitate human handwriting.
* Fantasy fonts are decorative/playful fonts.

![image](https://github.com/user-attachments/assets/c1ec7282-918b-48df-873e-7fbece00a72b)
Note: On computer screens, sans-serif fonts are considered easier to read than serif fonts.

EX:
![image](https://github.com/user-attachments/assets/37df4cf6-1feb-476f-915a-dbe09e77c9b4)

## The CSS font-family Property
Tip: The font-family property should hold several font names as a "fallback" system, to ensure maximum compatibility between browsers/operating systems. Start with the font you want, and end with a generic family (to let the browser pick a similar font in the generic family, if no other fonts are available). The font names should be separated with a comma.

EX:

![image](https://github.com/user-attachments/assets/9346a797-9300-4237-9092-6634fedfa52e)

## Web safe fonts are fonts that are universally installed across all browsers and devices
### Fallback Fonts

* However, there are no 100% completely web safe fonts. There is always a chance that a font is not found or is not installed properly.

p {
font-family: Tahoma, Verdana, sans-serif;
}


**## Best Web Safe Fonts for HTML and CSS**
* Arial (sans-serif)
* Verdana (sans-serif)
* Tahoma (sans-serif)
* Trebuchet MS (sans-serif)
* Times New Roman (serif)
* Georgia (serif)
* Garamond (serif)
* Courier New (monospace)
* Brush Script MT (cursive)


**Note: **Before you publish your website, always check how your fonts appear on different browsers and devices, and always use [fallback fonts]


## Commonly Used Font Fallbacks
* Serif
* Sans-serif
* Monospace
* Cursive
* Fantasy

## CSS Font Style
* normal - The text is shown normally
* italic - The text is shown in italics
* oblique - The text is "leaning" (oblique is very similar to italic, but less supported)



p.normal {
  font-style: normal;
}

p.italic {
  font-style: italic;
}

p.oblique {
  font-style: oblique;
}

![image](https://github.com/user-attachments/assets/d4ea3154-a047-4af6-8a0d-3c82c1ea8de9)

## Font Weight
p.normal {
  font-weight: normal;
}

p.thick {
  font-weight: bold;
}

## Font Variant
p.normal {
  font-variant: normal;
}

p.small {
  font-variant: small-caps;
}

![image](https://github.com/user-attachments/assets/f7f4c923-3b17-4598-b585-b5a52ab7b7cd)


## CSS Font Size
_The font-size value can be an absolute, or relative size._

Absolute size:

* Sets the text to a specified size
* Does not allow a user to change the text size in all browsers (bad for accessibility reasons)
* Absolute size is useful when the physical size of the output is known

Relative size:

* Sets the size relative to surrounding elements
* Allows a user to change the text size in browsers

### **Note: If you do not specify a font size, the default size for normal text, like paragraphs, is 16px (16px=1em).**

## Set Font Size With Pixels
Tip: If you use pixels, you can still use the zoom tool to resize the entire page.

## Set Font Size With Em
* To allow users to resize the text (in the browser menu), many developers use em instead of pixels.

* 1em is equal to the current font size. **The default text size in browsers is 16px**. So, the default size of 1em is 16px.

* The size can be calculated from pixels to em using this formula: **pixels/16=em**

* O tamanho do texto é fixo: sempre 16 pixels, independentemente da configuração do navegador ou do usuário.

* Isso pode ser um problema para acessibilidade: se alguém quiser aumentar o tamanho da fonte no navegador, o texto em px não aumenta.

* 1em significa: 100% do tamanho da fonte herdado do elemento pai.

* O texto ainda pode ter o mesmo tamanho visual que o de 16px (se o elemento pai for 16px).

* Mas agora ele é “relativo” — ou seja, se o usuário aumentar a fonte padrão do navegador, o texto também aumenta.

O visual do texto em em pode parecer igual ao do texto em px, mas usando em, o texto se adapta melhor às configurações do navegador e do usuário. Isso melhora a acessibilidade e a experiência do usuário.


## Use a Combination of Percent and Em

body {
  font-size: 100%;
}

h1 {
  font-size: 2.5em;
}

h2 {
  font-size: 1.875em;
}

p {
  font-size: 0.875em;
}


🔹 body { font-size: 100%; }
Isso define o tamanho da fonte do corpo (body) como 100% do tamanho padrão do navegador.

A maioria dos navegadores tem um valor padrão de 16px, então:

100% = 16px

Serve como base para os elementos filhos (como h1, h2, p), que usam em (unidade relativa ao font-size do pai).


🔹 h1 { font-size: 2.5em; }
2.5em significa: 2.5 vezes o tamanho da fonte do pai.

Como o body tem 16px, o h1 terá:

2.5 * 16px = 40px

Resultado: o título h1 ficará grande, com 40px de altura.


🔹 p { font-size: 0.875em; }
0.875em = 0.875 * 16px = 14px

O parágrafo terá um texto ligeiramente menor que o padrão (16px).

🧠 Importante sobre em:
* O em multiplica o tamanho da fonte do elemento pai.

* Se você usasse em dentro de outro elemento que já tem em aplicado, o valor seria cumulativo (isso pode causar problemas se não for controlado).





**## Responsive Font Size**
* The text size can be set with a vw unit, which means the "viewport width".

* That way the text size will follow the size of the browser window

![image](https://github.com/user-attachments/assets/dcfce064-4b2b-46c3-a69f-fa81cf273f6e)

Viewport is the browser window size. 1vw = 1% of viewport width. If the viewport is 50cm wide, 1vw is 0.5cm.


## How To Use Google Fonts
<head>
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Sofia">
<style>
body {
  font-family: "Sofia", sans-serif;
}
</style>
</head>




<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Trirong">
<style>
body {
  font-family: "Trirong", serif;
}
</style>



**Note:** When specifying a font in CSS, always list at minimum one fallback font (to avoid unexpected behaviors). So, also here you should add a generic font family (like serif or sans-serif) to the end of the list.

## Use Multiple Google Fonts
<head>
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Audiowide|Sofia|Trirong">
<style>
h1.a {font-family: "Audiowide", sans-serif;}
h1.b {font-family: "Sofia", sans-serif;}
h1.c {font-family: "Trirong", serif;}
</style>
</head>

### _**Note: Requesting multiple fonts may slow down your web pages! So be careful about that.**_

## CSS Great Font Pairings
Great font pairings are essential to great design.

Here are some basic rules to create great font pairings:
* 1. Complement
* 2. Use Font Superfamilies
* 3. Contrast is King
* 4. Choose Only One Boss

## Font ShortLand

The font property is a shorthand property for:
* font-style
* font-variant
* font-weight
* font-size/line-height
* font-family

![image](https://github.com/user-attachments/assets/21dc3891-7a9e-4038-9274-6a447c5f1b4c)


## CSS Icons
### Font Awesome Icons
<!DOCTYPE html>
<html>
<head>
<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>

<i class="fas fa-cloud"></i>
<i class="fas fa-heart"></i>
<i class="fas fa-car"></i>
<i class="fas fa-file"></i>
<i class="fas fa-bars"></i>

</body>
</html>

Icon reference: https://www.w3schools.com/icons/icons_reference.asp

## Bootstrap Icons
<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
</head>
<body>

<i class="glyphicon glyphicon-cloud"></i>
<i class="glyphicon glyphicon-remove"></i>
<i class="glyphicon glyphicon-user"></i>
<i class="glyphicon glyphicon-envelope"></i>
<i class="glyphicon glyphicon-thumbs-up"></i>

</body>
</html>

## Google Icons
<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
</head>
<body>

<i class="material-icons">cloud</i>
<i class="material-icons">favorite</i>
<i class="material-icons">attachment</i>
<i class="material-icons">computer</i>
<i class="material-icons">traffic</i>

</body>
</html>


## CSS Links
![image](https://github.com/user-attachments/assets/2d6e4646-3ed1-4805-aa1d-312d666fb8ae)

links can be styled differently depending on what state they are in.

The four links states are:

* a:link - a normal, unvisited link
* a:visited - a link the user has visited
* a:hover - a link when the user mouses over it
* a:active - a link the moment it is clicked

a:link {
  color: red;
}

/* visited link */
a:visited {
  color: green;
}

/* mouse over link */
a:hover {
  color: hotpink;
}

/* selected link */
a:active {
  color: blue;
}

##  When setting the style for several link states, there are some order rules:

* a:hover MUST come after a:link and a:visited
* a:active MUST come after a:hover

## Text-Decoration
a:link {
  text-decoration: none;
}

a:visited {
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

a:active {
  text-decoration: underline;
}

## Link Buttons
a:link, a:visited {
  background-color: #f44336;
  color: white;
  padding: 14px 25px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
}

a:hover, a:active {
  background-color: red;
}

Outro ex:
a:link, a:visited {
  background-color: white;
  color: black;
  border: 2px solid green;
  padding: 10px 20px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
}

a:hover, a:active {
  background-color: green;
  color: white;
}

## This example demonstrates the different types of cursors (can be useful for links):
<span style="cursor: auto">auto</span><br>
<span style="cursor: crosshair">crosshair</span><br>
<span style="cursor: default">default</span><br>
<span style="cursor: e-resize">e-resize</span><br>
<span style="cursor: help">help</span><br>
<span style="cursor: move">move</span><br>
<span style="cursor: n-resize">n-resize</span><br>
<span style="cursor: ne-resize">ne-resize</span><br>
<span style="cursor: nw-resize">nw-resize</span><br>
<span style="cursor: pointer">pointer</span><br>
<span style="cursor: progress">progress</span><br>
<span style="cursor: s-resize">s-resize</span><br>
<span style="cursor: se-resize">se-resize</span><br>
<span style="cursor: sw-resize">sw-resize</span><br>
<span style="cursor: text">text</span><br>
<span style="cursor: w-resize">w-resize</span><br>
<span style="cursor: wait">wait</span>


## CSS Selectors
CSS selectors are used to "find" (or select) the HTML elements you want to style.

We can divide CSS selectors into five categories:

Simple selectors (select elements based on name, id, class)
* [Combinator selectors](https://www.w3schools.com/css/css_combinators.asp) (select elements based on a specific relationship between them)

* [Pseudo-class selectors](https://www.w3schools.com/css/css_pseudo_classes.asp) (select elements based on a certain state)

* [Pseudo-elements selectors](https://www.w3schools.com/css/css_pseudo_elements.asp) (select and style a part of an element)

* [Attribute selectors](https://www.w3schools.com/css/css_attribute_selectors.asp) (select elements based on an attribute or attribute value)





## CSS Lists
* unordered lists (<ul>) - the list items are marked with bullets
* ordered lists (<ol>) - the list items are marked with numbers or letters

## Different List Item Markers
ul.a {
  list-style-type: circle;
}

ul.b {
  list-style-type: square;
}

ol.c {
  list-style-type: upper-roman;
}

ol.d {
  list-style-type: lower-alpha;
}

![image](https://github.com/user-attachments/assets/3dcfd803-3e3f-4db1-9398-438ec820f6c3)

## An Image as The List Item Marker
ul {
  list-style-image: url('sqpurple.gif');
}

![image](https://github.com/user-attachments/assets/55fdd0f4-b9cc-4042-b6b4-97925282ba92)

list-style-position: outside;" means that the bullet points will be outside the list item. The start of each line of a list item will be aligned vertically. This is default:

![image](https://github.com/user-attachments/assets/83e4d26b-09c4-4b14-b3da-194f20af8138)

list-style-position: inside;" means that the bullet points will be inside the list item. As it is part of the list item, it will be part of the text and push the text at the start:

![image](https://github.com/user-attachments/assets/c9bc2d25-3c7e-4953-8474-a3de54a561df)

ul.a {
  list-style-position: outside;
}

ul.b {
  list-style-position: inside;
}

## List - Shorthand property
ul {
  list-style: square inside url("sqpurple.gif");
}

* list-style-type (if a list-style-image is specified, the value of this property will be displayed if the image for some reason cannot be displayed)
* list-style-position (specifies whether the list-item markers should appear inside or outside the content flow)
* list-style-image (specifies an image as the list item marker)

## The CSS id Selector
* The id selector uses the id attribute of an HTML element to select a specific element.
* The id of an element is unique within a page
* write a hash (#) character, followed by the id of the element.
* **Note: An id name cannot start with a number!**


## CSS Tables
### Table Borders
table, th, td {
  border: 1px solid;
}

### Full-Width Table
table {
  width: 100%;
}


## Double Borders
Notice that the table in the examples above have double borders. This is because both the table and the <th> and <td> elements have separate borders.

### The border-collapse property sets whether the table borders should be collapsed into a single border:

table {
  border-collapse: collapse;
}

## Vertical Alignment

![image](https://github.com/user-attachments/assets/b32a914e-c0d1-4a14-8012-6f5f55da071b)

<style>
table, td, th {
  border: 1px solid black;
}

table {
  border-collapse: collapse;
  width: 100%;
}

td {
  height: 50px;
  vertical-align: bottom;
}

</style>

![image](https://github.com/user-attachments/assets/e1608c98-c8a8-48ca-a150-bdb245a6b341)

![image](https://github.com/user-attachments/assets/17ce10d1-b3ff-42a2-a0b5-653d0185b27f)

tr:hover {background-color: coral;}


## Striped Tables
For zebra-striped tables, use the nth-child() selector and add a background-color to all even (or odd) table rows:
tr:nth-child(even) {background-color: #f2f2f2;}


## CSS Responsive Table
A responsive table will display a horizontal scroll bar if the screen is too small to display the full content:

![image](https://github.com/user-attachments/assets/ea7670f0-2072-4995-bf34-875028b72f02)

Add a container element (like <div>) with overflow-x:auto around the <table> element to make it responsive:
**Note:** In OS X Lion (on Mac), scrollbars are hidden by default and only shown when being used (even though "overflow:scroll" is set).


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


## CSS Border Style
* dotted - Defines a dotted border
* dashed - Defines a dashed border
* solid - Defines a solid border
* double - Defines a double border
* groove - Defines a 3D grooved border. The effect depends on the border-color value
* ridge - Defines a 3D ridged border. The effect depends on the border-color value
* inset - Defines a 3D inset border. The effect depends on the border-color value
* outset - Defines a 3D outset border. The effect depends on the border-color value
* none - Defines no border
* hidden - Defines a hidden border


p.dotted {border-style: dotted;}
p.dashed {border-style: dashed;}
p.solid {border-style: solid;}
p.double {border-style: double;}
p.groove {border-style: groove;}
p.ridge {border-style: ridge;}
p.inset {border-style: inset;}
p.outset {border-style: outset;}
p.none {border-style: none;}
p.hidden {border-style: hidden;}
p.mix {border-style: dotted dashed solid double;}


![image](https://github.com/user-attachments/assets/a892e186-3217-4af7-9cfc-3b8f1ce82f6a)


## Specific Side Widths
Pode-se definir tamanhos diferentes para cada lado da borda.


## CSS Border Color
The border-color property is used to set the color of the four borders.

* name - specify a color name, like "red"
* HEX - specify a HEX value, like "#ff0000"
* RGB - specify a RGB value, like "rgb(255,0,0)"
* HSL - specify a HSL value, like "hsl(0, 100%, 50%)"
* transparent
**Note: If border-color is not set, it inherits the color of the element.**


## CSS Border - Shorthand Property
border-width
border-style (required)
border-color
p {
  border: 5px solid red;
}

### ## Left Border:

p {
  border-left: 6px solid red;
}

![image](https://github.com/user-attachments/assets/42e4ee13-e242-4289-997b-08d0e123ad65)


![image](https://github.com/user-attachments/assets/d635bf52-6142-4ec3-bc62-f4d912c4272b)


## CSS Rounded Borders
p {
  border: 2px solid red;
  border-radius: 5px;
}

## CSS Margins
All the margin properties can have the following values:

* auto - the browser calculates the margin
* length - specifies a margin in px, pt, cm, etc.
* % - specifies a margin in % of the width of the containing element
* inherit - specifies that the margin should be inherited from the parent element
**Tip: Negative values are allowed.**

## Margin - Shorthand Property
If the margin property has four values:

margin: 25px 50px 75px 100px;
top margin is 25px
right margin is 50px
bottom margin is 75px
left margin is 100px

p {
  margin: 25px 50px 75px 100px;
}

### **If the margin property has three values:**

margin: 25px 50px 75px;
top margin is 25px
right and left margins are 50px
bottom margin is 75px
p {
  margin: 25px 50px 75px;
}

### If the margin property has two values:

margin: 25px 50px;
top and bottom margins are 25px
right and left margins are 50px

p {
  margin: 25px 50px;
}


### If the margin property has one value:

margin: 25px;
all four margins are 25px

### The auto Value

* You can set the margin property to auto to horizontally center the element within its container.

* The element will then take up the specified width, and the remaining space will be split equally between the left and right margins.

![image](https://github.com/user-attachments/assets/f67bc515-a17c-427f-b876-841243b36cef)


![image](https://github.com/user-attachments/assets/7329a7c5-ec16-4e5f-8716-9f3dd9eddeb6)


### ## The inherit Value
![image](https://github.com/user-attachments/assets/75cc698e-8068-4f56-a466-dec227659502)

**## CSS Margin Collapse**
* Top and bottom margins of elements are sometimes collapsed into a single margin that is equal to the largest of the two margins.

* This does not happen on left and right margins! Only top and bottom margins!

![image](https://github.com/user-attachments/assets/12975649-dfc6-4992-b6e2-9e028900cf96)

Would be a total of 70px (50px + 20px). But due to margin collapse, the actual margin ends up being 50px.

## CSS Padding
The CSS padding properties are used to generate space around an element's content, inside of any defined borders.

* length - specifies a padding in px, pt, cm, etc.
* % - specifies a padding in % of the width of the containing element
* inherit - specifies that the padding should be inherited from the parent element
* Note: Negative values are not allowed.

![image](https://github.com/user-attachments/assets/02189a29-6d27-4ed7-8aad-083e906f14cb)

## Padding - Shorthand Property
![image](https://github.com/user-attachments/assets/34d31a2d-ad83-48d9-b5df-03a00a5c1630)

### If the padding property has three values:

padding: 25px 50px 75px;
* top padding is 25px
* right and left paddings are 50px
* bottom padding is 75px

![image](https://github.com/user-attachments/assets/ae86b782-75ce-4fc5-b200-7b34dda45ac0)

### If the padding property has two values:

padding: 25px 50px;
* top and bottom paddings are 25px
* right and left paddings are 50px

![image](https://github.com/user-attachments/assets/569d9665-111f-4bda-b44a-9c4ca8fd9e66)

### Padding and Element Width
![image](https://github.com/user-attachments/assets/a5f36994-e8af-4762-894f-67e171dfb959)
* The <div> element is given a width of 300px. However, the actual width of the <div> element will be 350px (300px + 25px of left padding + 25px of right padding)

## Use the box-sizing property to keep the width at 300px, no matter the amount of padding:
This causes the element to maintain its actual width; if you increase the padding, the available content space will decrease.
![image](https://github.com/user-attachments/assets/8ff15488-ec23-4713-b14b-a583160c17b6)


## CSS Height, Width and Max-width
* The height and width properties do not include padding, borders, or margins. It sets the height/width of the area inside the padding, border, and margin of the element.

### Values:
* auto - This is default. The browser calculates the height and width
* length - Defines the height/width in px, cm, etc.
* % - Defines the height/width in percent of the containing block
* initial - Sets the height/width to its default value
* inherit - The height/width will be inherited from its parent value

## Setting max-width
* The max-width property is used to set the **maximum width of an element.**

* The max-width can be specified in **length values, like px, cm, etc., or in percent (%) **of the containing block, or **set to none (this is default. Means that there is no maximum width).**

* The problem with the <div> above occurs **when the browser window is smaller than the width of the element (500px)**. The browser then adds a **horizontal scrollbar** to the page.

* In this situation, using max-width will improve the browser's handling of small windows.

* Tip:** Drag the browser window to smaller than 500px wide**, to see the difference between the two divs!

![image](https://github.com/user-attachments/assets/9b9aeb59-cf52-4f68-8b7c-d31407f49644)

* Note: The problem with the <div> above occurs when the browser window is smaller than the width of the element. The browser then adds a horizontal scrollbar to the page.

* Using max-width instead, in this situation, will improve the browser's handling of small windows. This is important when making a site usable on small devices:


## CSS Text
### Text Color
* a color name - like "red"
* a HEX value - like "#ff0000"
* an RGB value - like "rgb(255,0,0)"

**Important: High contrast is very important for people with vision problems**. So, always ensure that the contrast between the text color and the background color (or background image) is good!

## Text Alignment and Text Direction
* text-align
* text-align-last
* direction
* unicode-bidi
* vertical-align

## Text Alignment
* A text can be left or right aligned, centered, or justified.
* (left alignment is default if text direction is left-to-right, and right alignment is default if text direction is right-to-left)

When the text-align property is set to "justify", each line is stretched so that every line has equal width, and the left and right margins are straight (like in magazines and newspapers):

![image](https://github.com/user-attachments/assets/f6665aa3-97be-41c8-9523-7cea9105f2f9)

## The text-align-last property specifies how to align the last line of a text

![image](https://github.com/user-attachments/assets/95310daa-880f-4adc-b337-d5cae367fd37)


## The direction and unicode-bidi properties can be used to change the text direction of an element:

p {
  direction: rtl;
  unicode-bidi: bidi-override;
}

![image](https://github.com/user-attachments/assets/19404320-a332-4b9d-b275-1b5e2b012582)

## The vertical-align property sets the vertical alignment of an element.
![image](https://github.com/user-attachments/assets/a18246f3-91d4-4168-a55b-2bd914a5ca1c)

![image](https://github.com/user-attachments/assets/7ab7468b-f965-48b5-8b46-0a0e91a51ef2)

## CSS Text Decoration
* text-decoration-line
* text-decoration-color
* text-decoration-style
* text-decoration-thickness
* text-decoration

### Add a Decoration Line to Text
h1 {
  text-decoration-line: overline;
}

h2 {
  text-decoration-line: line-through;
}

h3 {
  text-decoration-line: underline;
}

p {
  text-decoration-line: overline underline;
}

![image](https://github.com/user-attachments/assets/51fd097d-56af-4133-b68f-601ce30c3939)

**Note:** It is not recommended to underline text that is not a link, as this often confuses the reader.

### Specify a Color for the Decoration Line
h1 {
  text-decoration-line: overline;
  text-decoration-color: red;
}

h2 {
  text-decoration-line: line-through;
  text-decoration-color: blue;
}

h3 {
  text-decoration-line: underline;
  text-decoration-color: green;
}

p {
  text-decoration-line: overline underline;
  text-decoration-color: purple;

### Specify a Style for the Decoration Line
h1 {
  text-decoration-line: underline;
  text-decoration-style: solid;
}

h2 {
  text-decoration-line: underline;
  text-decoration-style: double;
}

h3 {
  text-decoration-line: underline;
  text-decoration-style: dotted;
}

p.ex1 {
  text-decoration-line: underline;
  text-decoration-style: dashed;
}

p.ex2 {
  text-decoration-line: underline;
  text-decoration-style: wavy;
}

p.ex3 {
  text-decoration-line: underline;
  text-decoration-color: red;
  text-decoration-style: wavy;
}

![image](https://github.com/user-attachments/assets/67d1bfa8-c470-4fbb-a117-93c310aacb37)

### Specify the Thickness for the Decoration Line
h1 {
  text-decoration-line: underline;
  text-decoration-thickness: auto;
}

h2 {
  text-decoration-line: underline;
  text-decoration-thickness: 5px;
}

h3 {
  text-decoration-line: underline;
  text-decoration-thickness: 25%;
}


p {
  text-decoration-line: underline;
  text-decoration-color: red;
  text-decoration-style: double;
  text-decoration-thickness: 5px;
}


![image](https://github.com/user-attachments/assets/a696e1aa-6361-47d5-b11a-d8c77145ff4d)


## The Shorthand Property

* text-decoration-line (required)
* text-decoration-color (optional)
* text-decoration-style (optional)
* text-decoration-thickness (optional)

h1 {
  text-decoration: underline;
}

h2 {
  text-decoration: underline red;
}

h3 {
  text-decoration: underline red double;
}

p {
  text-decoration: underline red double 5px;
}

## Text Transformation
p.uppercase {
  text-transform: uppercase;
}

p.lowercase {
  text-transform: lowercase;
}

p.capitalize {
  text-transform: capitalize;
}

![image](https://github.com/user-attachments/assets/50bf457e-78b0-4186-b3da-55ddd24d902e)

## Text Spacing

* text-indent
* letter-spacing
* line-height
* word-spacing
* white-space
* Text Indentation

## The text-indent property is used to specify the indentation of the first line of a text:
p {
  text-indent: 50px;
}

![image](https://github.com/user-attachments/assets/f4eae592-ce65-4934-8afa-079c6348486e)

## Letter Spacing
h1 {
  letter-spacing: 5px;
}

h2 {
  letter-spacing: -2px;
}


![image](https://github.com/user-attachments/assets/dfd8ecf2-e776-4f37-912c-0eb61e1c71ef)


## Line Height
The line-height property is used to specify the space between lines:

p.small {
  line-height: 0.8;
}

p.big {
  line-height: 1.8;
}

![image](https://github.com/user-attachments/assets/f6d98784-7614-44e3-a878-eb489b4764b3)

## Word Spacing
p.one {
  word-spacing: 10px;
}

p.two {
  word-spacing: -2px;
}

![image](https://github.com/user-attachments/assets/21481967-626a-4437-a35c-ef9975eefcf1)

## White Space
The white-space property specifies how white-space inside an element is handled.

This example demonstrates how to disable text wrapping inside an element:
p {
  white-space: nowrap;
}

![image](https://github.com/user-attachments/assets/40ad0615-04f1-4e51-822b-0e8afb4e694d)

### White space (ou "espaço em branco") 
É qualquer espaço vazio entre os elementos ou dentro do conteúdo de um elemento HTML. Ele pode incluir:

* espaços normais ( )

* quebras de linha (enter)

* tabulações (\t)

* múltiplos espaços consecutivos

![image](https://github.com/user-attachments/assets/d74ccde5-0804-48b1-9a33-ea1577769dcc)

* _Mesmo **com vários espaços entre as palavras**, o navegador normalmente** exibe só um espaço**. Isso acontece porque, por padrão, o CSS **trata todos os espaços consecutivos como um único espaço**.

* nowrap não elimina os espaços em branco. Ele apenas impede que o texto quebre de linha automaticamente. Ou seja:

* Os espaços normais (como entre palavras) continuam aparecendo.

* O que não acontece é a quebra de linha automática quando o conteúdo ultrapassa a largura da caixa.

## CSS Text Shadow
In its simplest use, you only specify the horizontal shadow (2px) and the vertical shadow (2px):
![image](https://github.com/user-attachments/assets/a822b3d8-0af7-4f79-86b5-bebcc89d1fda)

![image](https://github.com/user-attachments/assets/678ed856-7619-43f3-b2dd-44b9ca28541c)

h1 {
  text-shadow: 2px 2px red;
}

![image](https://github.com/user-attachments/assets/711547d1-adea-4b68-9b2f-5df98c1f7c84)

h1 {
  text-shadow: 2px 2px 5px red;
}

O blur effect (efeito de desfoque) é um efeito visual que faz com que um elemento pareça embaçado, como se estivesse fora de foco — parecido com uma lente de câmera desfocada.

### Para que serve o efeito blur?
* Criar destaque para um elemento em primeiro plano (desfocando o fundo).

* Dar uma aparência de vidro fosco (glassmorphism).

* Criar transições suaves, sombras ou efeitos visuais modernos.

* Aplicar em imagens, fundos ou textos.

![image](https://github.com/user-attachments/assets/82890b2c-e68f-4536-9a57-c7e6a86861f6)


h1 {
  color: white;
  text-shadow: 1px 1px 2px black, 0 0 25px blue, 0 0 5px darkblue;
}


## CSS Combinators
A combinator is something that explains the relationship between the selectors.
* Descendant combinator (space)
* Child combinator (>)
* Next sibling combinator (+)
* Subsequent-sibling combinator (~)

### Descendant Combinator
The descendant combinator matches all elements that are descendants of a specified element.
![image](https://github.com/user-attachments/assets/58e4112c-ea8e-4e16-9ba5-572460eb676f)

## Child Combinator (>)
The following example selects all <p> elements that are children of a <div> element:

![image](https://github.com/user-attachments/assets/78f2b823-0b4f-4cb4-a7b4-4e6661c682db)

![image](https://github.com/user-attachments/assets/834bbab1-9dec-4ac0-a137-c4b2c60dfcf4)

## Next Sibling Combinator (+)
* The next sibling combinator is used to select an element that is directly after another specific element.

* Sibling elements must have the same parent element, and "adjacent" means "immediately following".

* The following example selects the first <p> element that are placed immediately after <div> elements:

![image](https://github.com/user-attachments/assets/fa59b3ca-98d6-4557-a0a1-f767f673662b)

![image](https://github.com/user-attachments/assets/88de8e42-ab43-4de0-88eb-a1245dd48f19)

## Subsequent-sibling Combinator (~)
The subsequent-sibling combinator selects all elements that are next siblings of a specified element.

![image](https://github.com/user-attachments/assets/431b6aca-9a12-4afd-a1ba-34b5481bbd0f)

![image](https://github.com/user-attachments/assets/97dba822-cc7c-4385-ad97-5d2dc53f0942)

![image](https://github.com/user-attachments/assets/1ae583b6-157e-4806-82de-f9f2befab036)

## What are Pseudo-classes?

A pseudo-class is used to define a special state of an element.

* Style an element when a user moves the mouse over it
* Style visited and unvisited links differently
* Style an element when it gets focus
* Style valid/invalid/required/optional form elements

![image](https://github.com/user-attachments/assets/bd3ee52c-bd12-4ccb-96c9-1633b033cf46)

![image](https://github.com/user-attachments/assets/81314c59-949e-4a85-bca3-a0537cf17ab0)

**Note:** a:hover MUST come after a:link and a:visited in the CSS definition in order to be effective! a:active MUST come after a:hover in the CSS definition in order to be effective! Pseudo-class names are not case-sensitive.

## Pseudo-classes and HTML Classes
Pseudo-classes can be combined with HTML classes:

![image](https://github.com/user-attachments/assets/302215a7-3b9c-4657-a1f6-9f3cb6abe6fc)

## Hover on div
An example of using the :hover pseudo-class on a div element:

![image](https://github.com/user-attachments/assets/55b9d857-0b9b-4d60-9033-2c91ac062a45)

## Simple Tooltip Hover

![image](https://github.com/user-attachments/assets/edc467ae-ac2e-4a2f-bf76-461402e08ff5)

## The :first-child Pseudo-class
specified element that is the first child of another element.

![image](https://github.com/user-attachments/assets/e441d32f-c153-42ce-a60e-bce5eee7ca7f)

![image](https://github.com/user-attachments/assets/123464fe-5d55-424e-bd66-fff1a1ee4b73)

![image](https://github.com/user-attachments/assets/81a67d77-9bd1-47a0-aa5f-5cf79ceb742a)

## The :lang Pseudo-class
The :lang pseudo-class allows you to define special rules for different languages.

In the example below, :lang defines the quotation marks for <q> elements with lang="no":

![image](https://github.com/user-attachments/assets/a11e9a19-c225-4350-9230-705d45deaacc)

## What are Pseudo-Elements?
A CSS pseudo-element is used to style specific parts of an element.

For example, it can be used to:

* Style the first letter or line, of an element
* Insert content before or after an element
* Style the markers of list items
* Style the viewbox behind a dialog box

## The ::first-line Pseudo-element

![image](https://github.com/user-attachments/assets/3d6dc9ab-82fc-451a-9419-fd920e6d233c)

![image](https://github.com/user-attachments/assets/69afe5c9-c851-4d9e-845f-d3efe6c9dbf2)


**Note:** The ::first-line pseudo-element can only be applied **to block-level elements.**

The following properties apply to the ::first-line pseudo-element:

## font properties
## color properties
## background properties
## word-spacing
## letter-spacing
## text-decoration
## vertical-align
## text-transform
## line-height
## clear


## The ::first-letter Pseudo-element

![image](https://github.com/user-attachments/assets/1583e366-58ba-44f1-a9b5-b18c259b435d)

Note: The ::first-letter pseudo-element can only be applied to block-level elements.

The following properties apply to the ::first-letter pseudo- element: 

* font properties
* color properties 
* background properties
* margin properties
* padding properties
* border properties
* text-decoration
* vertical-align (only if "float" is "none")
* text-transform
* line-height
* float
* clear

## Multiple Pseudo-elements

![image](https://github.com/user-attachments/assets/ee4a75c9-5c72-4c9d-b225-9e4bdc09aa59)

## CSS - The ::before Pseudo-element

![image](https://github.com/user-attachments/assets/a912a87d-0353-414e-8c15-05fee32d977f)

## CSS - The ::after Pseudo-element

![image](https://github.com/user-attachments/assets/7917a644-038f-4374-843b-0fcc18a3b31c)

## CSS - The ::marker Pseudo-element
The ::marker pseudo-element selects the markers of list items.

![image](https://github.com/user-attachments/assets/60a6eca5-3b84-40a8-9a93-3154237fbbe7)

## CSS - The ::selection Pseudo-element
The ::selection pseudo-element matches the portion of an element that is selected by a user.

The following CSS properties can be applied to ::selection: color, background, cursor, and outline.

![image](https://github.com/user-attachments/assets/017f3fc4-88a0-4156-b3ed-a0db24f47a45)


## CSS [attribute] Selector

![image](https://github.com/user-attachments/assets/864a14bc-d16b-4c1c-804d-89bd4a9f3d37)

## CSS [attribute="value"] Selector

![image](https://github.com/user-attachments/assets/ebdd36a8-b133-406f-a443-a2857caa8911)

## CSS [attribute~="value"] Selector

![image](https://github.com/user-attachments/assets/f18a696e-f7bb-446f-990e-9a81f67ada26)

## CSS [attribute|="value"] Selector
The [attribute|="value"] selector is used to select elements with the specified attribute, whose value can be exactly the specified value, or the specified value followed by a hyphen (-).

## Note: The value has to be a whole word, either alone, like class="top", or followed by a hyphen( - ), like class="top-text".

![image](https://github.com/user-attachments/assets/e280a04d-a838-4060-979c-209f6847def8)

## CSS [attribute$="value"] Selector
selector is used to select elements whose attribute value ends with a specified value.

![image](https://github.com/user-attachments/assets/0a78a34c-7a58-4a44-84e3-d2ca227e97fd)

## CSS [attribute*="value"] Selector
The [attribute*="value"] selector is used to select elements whose attribute value contains a specified value.

The following example selects all elements with a class attribute value that contains "te":
Note: The value does not have to be a whole word!  

![image](https://github.com/user-attachments/assets/4c19a169-dd33-44c9-a45a-a7ec5a3ff93b)

## Styling Forms

![image](https://github.com/user-attachments/assets/ec1064f9-9f3e-4873-ac93-e8e1cd1b295b)


## Automatic Numbering With Counters
To work with CSS counters we will use the following properties:

![image](https://github.com/user-attachments/assets/b6755721-0816-44b3-9a8c-f87d75fd2e9b)


* counter-reset - Creates or resets a counter
* counter-increment - Increments a counter value
* content - Inserts generated content
* counter() or counters() function - Adds the value of a counter to an element

![image](https://github.com/user-attachments/assets/909171c5-27bd-43cd-84c1-ad3b6ebdef8f)

![image](https://github.com/user-attachments/assets/a640c172-0e41-49d2-826f-591c4f50a2f4)


## Nesting Counters

![image](https://github.com/user-attachments/assets/1954f764-0c95-4661-b174-44fd9f60c4f4)

![image](https://github.com/user-attachments/assets/80f16711-e657-4c10-84b8-880044052517)

![image](https://github.com/user-attachments/assets/bb6de242-0618-4b9a-ada6-fce852a8b393)

![image](https://github.com/user-attachments/assets/3ac3cb05-06b1-4408-ab97-31579008a977)




## CSS Math Functions

The CSS math functions allow mathematical expressions to be used as property values.

Calc: (+ - * /)

![image](https://github.com/user-attachments/assets/1481fd8a-0435-4519-b272-06a100b6b4cf)

![image](https://github.com/user-attachments/assets/6e3bbde0-ce79-4167-b4e1-575ffc6c501c)

## The max() Function

Required. A list of comma-separated values - where the largest value is chosen

![image](https://github.com/user-attachments/assets/ac55a832-4b7a-488c-9cbd-1c5219637b1e)

![image](https://github.com/user-attachments/assets/2e484f91-a627-4f19-8f90-6e97c5cd8395)

## The min() Function

The min() function uses the smallest value, from a comma-separated list of values, as the property value.

![image](https://github.com/user-attachments/assets/869d5c00-4a7c-441e-86a3-997a35b74ba8)




































































































































