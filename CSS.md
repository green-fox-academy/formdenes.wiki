# This should be very long, css is very extensive.

## Table of content
* [Box model](https://github.com/formdenes/mystuff/tree/master/wiki/pictures/box-model)
* [Useful stuff](#useful-stuff)
* [Selectors](#selectors)
* [Declarations](#declarations)
* [Positioning](#positioning)
* [Flexbox](#flexbox)
* [Grid](#grid)

## Useful stuff
### Font spacing
![Font spacing](https://raw.githubusercontent.com/formdenes/mystuff/master/wiki/pictures/font.png?token=AqxLN_qa4cUH-WuNDkECivwxJGgM-wpEks5cT2ycwA%3D%3D)
### URL Font
![URL Font](https://raw.githubusercontent.com/formdenes/mystuff/master/wiki/pictures/url%20font.png?token=AqxLNyeOeasBY_C_oHw_qM1pEFmTE6G5ks5cT2y0wA%3D%3D)

## Selectors
| | |
| --- | --- |
| p  | Tag | 
| .brand | Class |
| #title | ID |

`!important`
* Can be <strong>applied</strong> _to_ _**specific**_ attributs instead of full rules.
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
***
## Positioning
|Property |Value |Description|
|---|---|---|
float: || takes the element out of the normal flow of the document
|| left;| floating element to the left
||right;|floating element to the right
`.title:after{content: ''; display: block; clear: both;` | | restoring normal document flow after floating
overflow: | hidden; | sets overflow to hidden
||visible;| sets overflow to visible
|| scroll 

## Flexbox
### Flex containers
```css
.flex-container{
  display: flex;
}
```


|Property|Value|Description|
|---|---|---|
flex-flow:|row| main axes is horizontal
flex-flow:|column;| main axes is vertical
flex-grow:| 1;|element will grow in the rate of `1`|
flex-shrink:| 1;|element will shrink in the rate of `1`|
flex-wrap: |nowrap | (default) no wrap|
||wrap;|Elements will wrap if they reach min-width|
||wrap-reverse;|elements wrap upwards|
flex-basis:|200px;|elements will have 200px starting size and shrink below that, if they cannot wrap|
flex: |1 0 200px;| grow, shrink, basis|
||1;|grow=1, shrink=0, basis=0|
justify-content:| center;| position flex elements on the main axes to the center|
||flex-start;|position flex elements on the main axes to the start|
||flex-end;|position flex elements on the main axes to the end|
||space-around;|position flex elements on the main axes with even spaces in between and half spaces on the start and end|
||space-between;|position flex elements on the main axes with even spaces in between|
align-items:||same as justify-content|position flex elements on the cross axes
order:|0;|(default) lower number goes first, higher ones go to later




## Grid
|Name|Value|
|---|---|
|grid-template-columns|100px 200px;|
||20% 50%|
|grid-template-area|200px 300px;|
||40% 60%|
|grid-template|200px 300px/100px 200px;|
||40% 60%/20% 50%;|
|grid-template-area|
|grid-gap|20px 10px; <br> rows columns|
|grid0row-start/grid-row-end|1;/3/|
||span 2; <br>relative|
|grid-column-start/grid-column-end|1;/3;|
||span 2; <br>realtive|
|grid-area|2/3/4/span 5;|
||row start / coumn start / row end / column end|

|||
|---|---|
|grid-template-areas|"header header" <br> "nav nav" <br> "left right" <br> "footer footer";|
|justify-items|start; end; center; stretch;|
|justify-content|start; end; center; stretch; space-around; space-between; space-evenly;|
|justify-self|start; end; center; stretch;|
|align-items|start; end; center; stretch;|
|align-content|start; end; center; stretch; space-around; space-between; space-evenl;|
|align-self|start; end; center; stretch;|
|grid-auto-rows| px; %; fr;|
|grid-auto-columns| px; %; fr;|
|grid-auto-flow|row; column; dense;|


[Top](#table-of-content)