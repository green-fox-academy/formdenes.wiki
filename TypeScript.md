# TS everywhere 
## Table of content
* [Strings](#strings)
* [Arrays](#arrays)
* Functions
* [Data structures](#data-structures)
* Drawing
* [Classes, objects](#classes-and-objects)

## Stings


## Arrays
|Methods | Description|
|---|---|
|concat() | returns a new array that had concatenated with the old and new one |
|every()| returns true if every element of the ~ satisfies the expression|
|filter()| returns a new array which contains only the elements, which satisfies the expression|
|forEach()| calls a function for every element of the ~|
|indexOf()|returns the index of a specified value within the ~. Returns -1 if its not found.|
| join()| joins all elements into a string|
|lastIndexOf()| returns the last index of a specified value within the ~. Returns -1 if its not found.|
|map()|Creates a new array with the results of calling a provided function on every element in this array|
|pop()|Removes the last element from an array and returns that element.|
|push()|Adds one or more elements to the end of an array and returns the new length of the array.|
|reduce()|Apply a function simultaneously against two values of the array (from left-to-right) as to reduce it to a single value.|
|reduceRight()|Apply a function simultaneously against two values of the array (from right-to-left) as to reduce it to a single value.|
|reverse()|Reverses the order of the elements of an array -- the first becomes the last, and the last becomes the first.|
|shift()|Removes the first element from an array and returns that element.|
|slice()|Extracts a section of an array and returns a new array.|
|some()|Returns true if at least one element in this array satisfies the provided testing function.|
|sort()|Sorts the elements of an array.|
|splice()|Adds and/or removes elements from an array.|
|toString()|Returns a string representing the array and its elements.|
|unshift()|Adds one or more elements to the front of an array and returns the new length of the array.|

## Data structures

## Classes, and objects

```typescript
class Car{
  //field
  engine:string;

  //constructor
  constructor(engine:string) {
    this.engine = engine;
  }
  
  //function/method
  disp():void {
    console.log("Engine is : "+this.engine);
  }
}
```
### Crating new instance of the object
```typescript
//create an object
let obj = new Car("Engine 1");
```
### Accessing Attributes and Functions
```typescript
//access the field
console.log("Reading attribute value Engine as: " + obj.engine); //Reading attribute value Engine as: Engine 1
//access the function
obj.disp(); //Function displays Engine is: Engine 1
```
### Class inheritance - child classes
```typescript
class Shape{
  Area:number;
  
  constructor(a:number){
    this.Area = a;
  }
}

class Circle extends Shape{
  disp():void {
    console.log("Area of the circle: " + this.Area);
  }
}
let obj = new Circle(223);
obj.disp(); //Ara of the Circle: 223
```

[Top](#table-of-content)