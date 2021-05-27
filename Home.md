Welcome to the test wiki!

[[_TOC_|levels = 3]]

```php
function some_func () {
    return true;
}
```

italics with *asterisks* or _underscores_.

bold with **asterisks** or __underscores__.

italics & bold with ***aster*isks** or ___underscores___ or _underscores and **asterisks**_.

Strikethrough with ~~two tildes~~

![Alt Text 1](https://snickersdayout.com/images/logo.png "Hover/Title Text 1")
![Alt Text 2][logo]

[Relative Link](Title-with-Spaces - 2-b "Hover/Title Link Text")
[Link Text](http://example-url.com "Hover/Title Link Text")
[Reference Text A][reference text A]
[Reference Text 1][1]
[Repeated Link]

[reference text A]: http://example-url.com
[1]: http://example-url.com
[repeated link]: http://example-url.com "Hover/Title Repeated Link Text"
[logo]: https://snickersdayout.com/images/logo.png "Hover/Title Text 2"

<http://example-url.com> 

// Unordered can be asterisks, plus or minuses
// Nested levels are indented by two spaces
// Any number gets converted an li tag, so it's easiest to always use 1.

Unordered List...

* List Item asterisk
  - Nested List Item
    - Nested List Item
+ List Item plus
  - Nested List Item
- List Item minus
  1. Nested List Item

Ordered List...

1. List Item A
  1. List Item Aa
    1. List Item Aaa
1. List Item B
10. List Item C

To Do List...

* [ ] task item
* [x] task item (done) 

> block quote line one
>
> block quote line three

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote.

> nested
>> block
>>> quotes

Inline `code` has `back-ticks around` it.

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

```html
HTML indicated, Let's throw in a button text.
```

```
No language indicated, so no syntax highlighting.
```


# Use 3 underscores, hyphens or asterisks

___
_ _ _
---
- - - 
***
* * * 


# H1
## H2
### H3
#### H4
##### H5
###### H6

Alternatively, for H1 and H2, an underline-ish style:

Alt-H1
======

Alt-H2
------

// Columns are aligned using the colon
// Outer pipes (|) are optional

|  Column A    | Column B     |
| :----------- | :----------: |
| Row 1 Cell A | Row 1 Cell B |
| Row 2 Cell A | Row 2 Cell B |

|a|bb|ccccccc|
|-|-:|:-:|
|ddddd|eeeeeee|f|
|a|bb|ccccccc|
|ddddd|eeeeeee|f|
|a|bb|ccccccc|
|ddddd|eeeeeee|f|