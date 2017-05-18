# Mixing vs `@extend`ing
Harry at CSS Wizardry gives a [great explanation](https://csswizardry.com/2014/11/when-to-use-extend-when-to-use-a-mixin/) of this. His tl;dr:

> Use @extend for same-for-a-reason; use a mixin for same-just-because.

His article is very well written, and here's my takeaway:

- `@extend %placeholder` should only be used when there is an inheritance type of relationship - that is, you're *making an **extension** of something*. The example he gives has a plain button, and then positive, negative and neutral buttons which are extensions of the plain button.

- I kind of think of mixins as the default approach. He uses an example where the default font for a webpage requires both the font family and the font weight to be set, and these need to be applied to many elements on the page. He addresses two common concerns that stem from the fact that the Sass processor just "copies and pastes" the properties of a mixin (that doesn't have parameters):
  1) the resulting CSS won't be "dry" but it doesn't matter from a development perspective because we are only specifying it one place in our Sass files
  2) the "wetness" also doesn't matter from a performance / file size perspective because "Gzip favours repetition, so that will almost entirely negate the costs of the slight added filesize"

- `@extending` makes copies of the selectors, while mixing makes copies of the properties

You should probably never `@extend` a class, as [is described by Chris at 8 Gram Gorilla](http://8gramgorilla.com/mastering-sass-extends-and-placeholders/) (Harry doesn't really get into this in his post, maybe because it's somewhat well known to be a bad idea?)

My tl;dr:
> Use `@extend` if you are **extending** something else, use a mixin if you want to **include** some set of properties.