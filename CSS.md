# This should be very long, css is very extensive.

## Table of content
* [Selectors](#selectors)
* [Declarations](#declarations)


## Selectors
| | |
| --- | --- |
| p  | Tag | 
| .brand | Class |
| #title | ID |

`!important`
* Can be applied to specific attributs instead of full rules.
* It will override any style no matter how specific it is.
* Avoid using it! 

***
## Declarations
| Property | Value | Description |
| --- | --- | --- |
| color: | blue; |
| background-color: | blue; |
| opacity: | 1; |
| font-family: | fonttype; | 
| | "Courier New" | if it's more than 1 word |
| | "Times",serif; | fallback font|
| font-size: | 12px; |
| font-weight: | normal; | default |
| | bold; |
| | 400; | default |
| | 100-900; |
|font-style:| normal: | default|
||italic;|
| word-spacin:|0.25em;|default|
|letter-spacing:| ua.|
text-transform:|uppercase;|
||lowercase;|
|text-align:| center;|default|
||left;|
||right;|
|line-height: | 1.2;|
| |12px;|
|background-image:|url("https://www.example.com/image.jpg");|
| | url("images/mountains.jpg");|
||
|margin:| 30px 20px 15px 5px;|top right bottom left|
||30px 15px;|top-bottom right-left|
||auto;|
||25%;|
|padding:|same as margin|
|border-top| width| 1px|
||color|blue|
||style|dashed, dotted, double, groove, inset, outset, ridge, solid|
||radius:|
|box-sizing:|content-box;|default|
||border-box;|
|position:|static;|default|
||relative;|top: 20px; <br>bottom: 50%;<br>left:<br>right:|
||absolute;|ua.|
||fixed;|ua|
|display:|inline;|
||block;|https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements|
||inline-block;|
||grid;|
|depth|z-index:|2;|
||float:|left;right;
||clear:|left;| the left side of the element will not touch any other element within the same containing elemnt.|
|||right;|the right side of the element will not touch any other element within the same containing elemnt.|
|||both;|neither side ofthe element will touch any other element within same containing element.|
|||none;|the elemnt can touch either side.|

[Top](#table-of-content)