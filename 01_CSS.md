## center an object
in some cases this works:
```
margin: 100px auto 94px;
```
but in some cases does not work. mostly for images. to make sure object is centered:

simple:
```
  width: 800px;
  margin: 80px calc((100vw - 800px) / 2) 0;
```
adaptive:
```
  width: 77%;
  max-width: 800px;
  margin: 80px max(calc((100vw - 800px) / 2), 163px) 0;
  border-radius: 50px;
```
## Animation
### Method 1
define a keyfram:
```
    @keyframes appearBtn {
      0% {
        opacity: 0;
        transform: scale(0);
      }
      100% {
        opacity: 1;
        transform: scale(1);
      }
    }
```
add animation attribute:
```
    button {
      animation: 300ms ease-in-out 0s 1 appearBtn;
    }

// duration - type - delay - repeat - keyframe function
```
### Method 2
this method is simpler but more limited. define the transition:
```
button {
   opacity: 1;
   transition: opacity 0.5s ease-out;
}
```
change it on a behavior
```
button:hover{
   opacity: 0.8;
}
```
or when JS changes the classes (or attributes directly):
```
button.active{
   opacity: 0.8;
}
```
## Style a file upload input
you should hide the input, wrap it inside a `label`, and then style the label

[reference](https://stackoverflow.com/questions/572768/styling-an-input-type-file-button)