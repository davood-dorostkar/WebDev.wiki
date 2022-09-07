## Exception handling
at least one of `catch` and `finally` are needed. If you do not use `catch`, it runs but does not handle errors.
```
try {
  document.getElementById("device");
} catch {
  console.log("ERROR");
} finally {
  console.log("ENDED");
}
```
you can catch the error content:
```
try {
  document.getElementById("device");
} catch (er) {
  console.log(er);
}
```
you can throw custom error:
```
try {
  if (!document.getElementById("device")) {
    throw new Error("New error");
  }
  console.log("No error");
} catch (er) {
  console.log(er);
}
```
or a JSON-like error:
```
try {
  throw {
    number: 101,
    message: "Error occurred",
  };
} catch (ex) {
  alert(ex.number + "- " + ex.message);
}
```
## English <-> Persian character
add [persianJs](https://github.com/davood-dorostkar/WebDev/blob/main/JS/persianDigits/persian.min.js) library to HTML. [Full Documentation](http://usablica.github.io/persian.js/)

to convert english numbers to persian in JavaScript:
```
DateTime = persianJs(DateTime).englishNumber();
```
## Mouse cursor shape
to change the mouse shape:
```
document.body.style.cursor = 'crosshair';
```
a list of available options for cursor type: [List](https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_style_cursor2)
## Strings
### Remove characters
remove 2 characters from the end
```
var str = "hello";
str.slice(0, -2);
```
### String to numerical
```
parsInt(str)
```
```
parseFloat(str)
```
### Parse Json
```
let x = {'name':'john','age':'29','alive':true};
let data = JSON.parse(x);
if (data.alive)
{
console.log(data.name);
console.log(data.age);
}
```
### Remove `spaces` from string:
```
str = str.replace(/\s+/g, '');
```
## CSS Styles
### Get element CSS style value
from inline style:
```
element.style.opacity;
```
from current style no matter where it is defined:
```
window.getComputedStyle(element).opacity;
```
## Loops
> `let`: does not manipulate global variables

> `var`: manipulates global variables

type 1:
```
for (let i = 0; i < 5; i++) {
  //
}
```
type 2:

this can be `key` in `object` or `element` in `array`
```
for (let x in y) {
  //
}
```
type 3:
```
array.forEach(myFunction);
```
type 4:
```
for (let x of list) {
  // 
}
```
### To access index:
```
myArray.forEach(function (value, i) {
    console.log('%d: %s', i, value);
});
```
or
```
for (const [i, value] of myArray.entries()) {
    console.log('%d: %s', i, value);
}
```
## Modules
By making JS modules, you can connect multiple script files, and encapsulate distinct functionalities in different files. To define a module, insert the javascript file in HTML with `type="module"`. This is the main source code that will use other sources.
```
<script type="module" src="/scripts/main.js"></script>
```
let's say we have a `main.js` and `resource.js`; in the _resource_ file, export whatever function or variable you need to use:
```
export function DoSomething() {
//
}
```
then in the _main_ file, import them like:
```
import { DoSomething } from "./resource.js";
```
if you need to use variables of _main_ inside _resource_, the best practice is to pass them as arguments, rather than exporting them back to _resource_:
```
// resource.js
export function foo(var1, var2, var3)
{
//
}
```
```
// main.js
import { foo } from "./resource.js";
var var1, var2, var3;
foo(var1, var2, var3);
```
## Event Handling
simple events:
```
btn.addEventListener("click", OnBtnClicked);
function OnBtnClicked(){
console.log('triggered');
}
```
if you want to access global objects assign the function to a variable (the difference needs more survey, but this way works better):
```
btn.addEventListener("click", OnBtnClicked);
var OnBtnClicked = () => {
  StateMachine.CurrentPage++;
  console.log(StateMachine.CurrentPage);
};
```
## Custom events
make a new event:
```
const btnClicked = new Event("btnClicked");
```
trigger the event excactly wherever you want:
```
// CODE
// CODE
document.dispatchEvent(btnClicked);
// CODE
// CODE
```
catch it wherever you want:
```
document.addEventListener("btnClicked", () => {
    // DO SOMETHING
  });
```
> if you are using modules (having multiple encapsulated files), the event is defined globally and you do not need to import it manually.
## Data manipulation
```
data.pop()
```
```
data.split()
```
```
data.split(".", 1)
```
### Select custom element arrays by index:
> start: Optional. Start position. Default is 0. Negative numbers select from the end of the array.

> end: Optional. End position. Default is last element. Negative numbers select from the end of the array.
```
array.slice(start, end)
```
### Convert Nodelist to Array
```
let rows = document.querySelectorAll("tr");
rowsArray = Array.from(rows);
```
### Find index of element form nodelist
```
let index = Array.from(nodelist.children).indexOf(element);
```
## Passing Functions
definition:
```
function square(x){
return x*x;
}

function manipulation(value, func){
func(value);
}
```
Usage:
```
manipulation(3,square);
```
## Unit Testing
### Install
[configuring jest](https://github.com/amin-amani/DjangoTutorials/wiki/021_JS-unit-testing) 

You can also configure it interactively with (you must have a `package.json` in the root. it can be empty):
```
jest --init
```
To create a `package.json` run:
```
npm init
```
### Mock window
when testing, you do not have access to the `window` object, as it is not defined. To mock a window you can:
```
let windowSpy;
beforeEach(() => {
  windowSpy = jest.spyOn(window, "window", "get");
});
afterEach(() => {
  windowSpy.mockRestore();
});
```
then set any variable you need like:
```
  windowSpy.mockImplementation(() => ({
    event: {
      key: PressedKey,
    },
  }));
```
then test it like:
```
expect(window.event.key).toEqual("r");
```
### Specific test
test only certain (one or more) unit test:
```
test.only("only this test is run",()=>{
///
}
```
skip certain unit test:
```
test.skip("only this test is run",()=>{
///
}
```
run certain tests with interactive mode:
```
jest --watch
```
[guide](https://codewithhugo.com/run-skip-single-jest-test/)
### Test canvas
if you have `canvas` in your code, you should install it first:
```
npm i --save-dev canvas
```
## Modern ES6 syntax
[good guide](https://www.freecodecamp.org/news/learn-modern-javascript/)
## Canvas
initialize a canvas:
```
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const image = new Image();
```
draw an image inside a canvas:
```
ctx.drawImage(image, 0, 0);

or

ctx.drawImage(image, 0, 0, canvas.clientWidth, canvas.clientHeight);
// image obj -- origin x position (relative to screen) -- origin y position -- image width -- image height
```
### Image original size
```
const OriginalWidth = image.naturalWidth;
const OriginalHeight = image.naturalHeight;
```
### Preserve actual image aspect ratio
```
const OriginalWidth = image.naturalWidth;
const OriginalHeight = image.naturalHeight;

canvas.width = canvas.clientWidth;
canvas.height = canvas.width * (OriginalHeight / OriginalWidth);
```
### Type inside canvas
```
ctx.beginPath();
ctx.textAlign = "left";
ctx.textBaseline = "top";
ctx.font = "lighter 15px courier";
ctx.fillStyle = "white";
ctx.fillText(text,StartPositionX,StartPositionY);
```
### make a filled rectangle
```
ctx.beginPath();
ctx.fillStyle = "white";
ctx.fillRect(
    StartPoint.x,
    StartPoint.y,
    Width,
    Height
  );
```
### make a stroke rectangle
```
ctx.beginPath();
ctx.lineWidth = "1";
ctx.strokeStyle = "rgba(0,255,0,1)";
ctx.rect(
    StartPoint.x,
    StartPoint.y,
    Width,
    Height
);
```
## Form Data
print data inside a form:
```
for(var pair of formData.entries()) {
   console.log(pair[0]+ ': '+ pair[1]);
}
```
## Colors
Hex to RGBA:
```
function HexColorToRGBA(color, alpha) {
  var r = parseInt(color.slice(1, 3), 16),
    g = parseInt(color.slice(3, 5), 16),
    b = parseInt(color.slice(5, 7), 16);
  return `rgba(${r},${g},${b},${alpha})`;
}
```

RGB to RGBA:
```
function RGBColorToRGBA(color, alpha) {
  color = color.slice(4).slice(0, -1);
  let r = parseInt(color.split(",")[0]);
  let g = parseInt(color.split(",")[1]);
  let b = parseInt(color.split(",")[2]);
  return `rgba(${r},${g},${b},${alpha})`;
}
```
## Javascript Debugging
very well explained in [This video](https://www.youtube.com/watch?v=eGpCdJ8DDaM)

Options(I liked option 3):

1. Using `console.log()`

2. Using `debugger;`

3. Using `Sources` section in browser

4. Using `Debugger for Chrome` in VScode

## Switch-case
```
 switch (type) {
        case "number":
            context += 1;
          break;
        case "radio":
            context += 2;
          break;
        case "checkbox":
            context += 3;
          break;
      }
```
same statement for multiple cases:
```
 switch (type) {
        case "number":
        case "text":
            context += 1;
          break;
        case "radio":
            context += 2;
          break;
        case "checkbox":
            context += 3;
          break;
      }
```
## Dictionaries
### find key by its value:
```
function getKeyByValue(obj, value) {
  return Object.keys(obj).find(key => obj[key] === value);
}
```
### check if dictionary obj has specific property(key):
```
const object1 = {
  prop: 'exists'
};

console.log(Object.hasOwn(object1, 'prop'));
// expected output: true
```
## Function binding
you can give custom `this` to functions like:
```
let user = {
  firstName: "John"
};

function func() {
  alert(this.firstName);
}

let funcUser = func.bind(user);
funcUser(); // John
```
> Note: the `event`s do not need to be input to the function, they are automatically imported and you can access the event inside the function with keyword `event`.

[good explanation](https://javascript.info/bind)

[bind function with arguments](http://adripofjavascript.com/blog/drips/partial-application-with-function-bind.html)
## Global Variables
there are a lot of variables defined globally and can be accessed everywhere, like `event`. you can see a list of them by:
```
Object.keys( window );
```
For example, One can access the current event through `window.event`. Just using `event` is implicitly accessing `window.event`.
## Get Children
```
let cells = row.children;
```