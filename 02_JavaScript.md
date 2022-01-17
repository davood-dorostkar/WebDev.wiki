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