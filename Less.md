### & sign

Used to append to a parent element

```
a {
   color:#ff0000;
   &:hover {
      color:#0000ff;
   }
}
```

equals

```
a {
   color:#ff0000;
}

a:hover {
   color:#0000ff;
}
```

### @media rule
The @media rule is used in media queries to apply different styles for different media types/devices.

```
@media only screen and (max-width: 600px) {
  body {
    background-color: lightblue;
  }
}
```