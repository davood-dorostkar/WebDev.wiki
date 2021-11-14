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