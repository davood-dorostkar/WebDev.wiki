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