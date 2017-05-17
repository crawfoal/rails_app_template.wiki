# Mixing vs `@extend`ing
Harry at CSS Wizardry gives a (great explanation)[https://csswizardry.com/2014/11/when-to-use-extend-when-to-use-a-mixin/] of this. His tl;dr:

> Use @extend for same-for-a-reason; use a mixin for same-just-because.

His article is very well written, and here's my takeaway:

- `@extend %placeholder` should only be used when there is an inheritance type of relationship - that is, you're making an *extension* of something. Here is his example:

```scss
.btn,
%btn {
    display: inline-block;
    padding: 1em;
}

.btn-positive {
    @extend %btn;
    background-color: green;
    color: white;
}

.btn-negative {
    @extend %btn;
    background-color: red;
    color: white;
}

.btn-neutral {
    @extend %btn;
    background-color: lightgray;
    color: black;
}
```

- You should probably never `@extend` a class, as is described by Chris at 8 Gram Gorilla [http://8gramgorilla.com/mastering-sass-extends-and-placeholders/] (Harry doesn't really get into this in his post, maybe because it's somewhat well known to be a bad idea?)