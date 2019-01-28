# This page is all about HTML

## Expect multiple subpages, e.g. different type of tags deserve different page.

## Table of Content
* [Useful Things](#useful-things)
* [Tags](#tags)
* [Tables](#tables)
* [Forms](#forms)

## Useful things
### Identifier attributes
* Id
  * Unique identifier
* Class
  * Identifier used multiple times
### Comments
```
<!--     -->
```
### HTML Anatomy
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>My test page</title>
  </head>
  <body>
    <img src="images/firefox-icon.png" alt="My test image">
  </body>
</html>
```
### HTML Element
![HTML Element](https://raw.githubusercontent.com/formdenes/mystuff/master/wiki/pictures/grumpy-cat-small.png?token=AqxLN2sbjNRwx0DpoluQVDJbZMnP1gjIks5cT2rFwA%3D%3D)
***
## Tags
| Tag | Name | Attribute | Description |
| --- | --- | --- | --- |
| \<p>\</p> | Paragraph |
| \<span>\</span> | Separate small pieces of content that are on the same line |
| \<br> | Line break |
| \<h1>\</h1> | Headings |
| \<ul>\</ul> | Unordered list |
| \<ol>\</ol> | Ordered list |
| \<li>\</li> | Items on the list |
| \<dl>\</dl> | Definition list | \<dt>\</dt> | Title of definition |
| | | \<dd>\</dd> | Description of definition |
| \<a>\</a> | Links | href="" | link |
| | | target="_black" | Opens in new tab |
| \<img> | Image (empty) | src="" | link |
| | | width="100%" | Fills hole page|
| | | alt="" | Alt text instead of image. |
| | | title="" | Hover title |
| \<video>\</video> | Video | src="" | Source |
| | | controls | Basic video controls | 
| \<div>\</div> | Div tag | 
| \<link> | Link CSS file to HTML doc. (empty) |
### Inline styles tags
* `<em></em>`   italic
* `<strong></strong>`    bold
***
## Tables
| Tags | Name | Attribute | Description |
| --- | --- | --- | --- |
| \<table>\</table> | Table element |
| \<thead>\</thead> | Table head |
| \<tbody>\</tbody> | Table body |
| \<tfoot>\</tfoot> | Table footer |
| \<tr>\</tr> | Table row |
| \<td>\</td> | Table data| colspan="2" | Data spans 2 columns |
| | | rowspan="2" | Data spans 2 rows |
| \<th>\</th> | Table heading | scope="" | row, col |
***
## Forms
* `<form></form>`
* Attributes
  * `action="/example.html"`
  * `method="POST"`
### Elements
| Tags | Name | Attribute | | | | | 
| --- | --- | --- | --- | --- | --- | --- |
| \<section>\</section> | 
| \<input>\</input> | type="text" | name="" | value="" | id="" <br> for the label | list="" <br> used with datalist |
| | type="password" | 
| | type="number" | | | | step="1" |
| | type="range" | | | | step="1" | min="" <br> max="" |
| | type="checkbox" | name | value | id |
| | type="radio" | name | value | id |
| | type="submit" | value |
| \<select>\</select> | id | name |
| | \<option>\</option> | value |
| \<datalist>\</datalist> | id | | | | | used with input type text, and options |
| \<textarea></textarea> | name | id | rows="3" | cols="30" |
| \<label>\</label> | for="" <br> input id |
### Data validation
| Element | Attributes | | 
| --- | --- | --- |
| | required |
| \<input>\</input> | type="number" | min="" <br> max="" |
| | | minlength="" <br> maxlength="" |
| | pattern="[0-9]{14,16}" | [More about regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) |


[Top](#this-page-is-all-about-html)