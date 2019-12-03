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