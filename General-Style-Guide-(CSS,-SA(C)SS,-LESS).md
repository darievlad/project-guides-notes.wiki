## 1. General Rules

* Don't try to prematurely optimize your code; keep it readable and understandable.
* All code should look like a single person typed it, even when many people are contributing to it.
* Strictly enforce the agreed-upon style.

## 2. Indentation
Use 2 spaces instead of TAB. Don’t use tabs and mixed tabs or spaces for your markup

**Don't:**

```CSS
#nav {
      color: #ccc;
}
```

**Do:**

```CSS
#nav {
  color: #ccc;
}
```

## 3. Comments

Take time to describe components, what they are used for, etc. Don't force other developers to guess what you've done with uncommon or non-obvious code.

Keep comments as simple and short as possible.

* Place comments on a new line above their subject.
* Keep line-length to a sensible maximum, e.g., 80 columns.
* Break large CSS code into sections for general readability.

To break code into **sections** use the following comment style:

```CSS
/*===========================*/
/* Section START */
/*===========================*/

...

/*===========================*/
/* Section END */
/*===========================*/

```

To make a **single-line comment** use regular comment style:

```CSS
/* Single-line Comment */
```

When needed use **multi-line commenting**:

```CSS
/**
 * Comment line 1
 * Comment line 2
 * Comment line ...
 */
```

**Full-case usage:**

```CSS
/*=======================================================*/
/* Navigation START */
/*=======================================================*/

/* @data-state with value 12 stands for dangerous state. */

.navigation__item[data-state="12"]{
  color: #ccc;
}

.navigation__link {
  font-size: 13px;
}

/**
 * TODO: Finish Navigation Section.
 * 1. Make a dropdown
 * 2. Reconsider using data-state="12"
 * 3. Play with the kitten
 */

/*=======================================================*/
/* Navigation END */
/*=======================================================*/
```

## 4. Formatting

1. Use one discrete selector per line in multi-selector rulesets.
2. Include a single space before the opening brace of a ruleset.
3. Include a single space after the colon of a declaration, e.g., `color: #333;`
4. Use lowercase and shorthand hex values where possible, e.g., `#fff`.
5. Use double quotes consistently.
6. Quote attribute values in selectors, e.g., `#nav[data-state="active"]`.
7. Avoid specifying units for zero-values, e.g., `margin: 0;`.
8. Avoid using leading-zero in floating-point numbers, e.g., `opacity: .3`
9. Include a space after each comma in comma-separated property or function values, e.g., `255, 255, 255`
10. Include a semi-colon at the end of the last declaration in a declaration block.
11. Place the closing brace of a ruleset in the same column as the first character of the ruleset.
Separate each ruleset by a blank line.
12. Use hex over rgb.
13. Use rgba for creating transparent color.
14. Avoid using color names, e.g., "red", "white", etc.
15. Use shorthand CSS properties where possible.

**Example:**

```CSS
.selector-a,
.selector-b {
  background: #eceaeb;
  font: 700 14px/2 "Helvetica Neue", Roboto, sans-serif;
  -webkit-border-radius: 3px;
     -moz-border-radius: 3px;
          border-radius: 3px;
}
```

You can use single-line declarations if selector has only 1 property:

```CSS
.selector-a { color: #fff; }
.selector-b { color: #ccc; }
.selector-c { color: #000; }
```

Long, comma-separated property values - such as collections of gradients or shadows - can be arranged across multiple lines in an effort to improve readability and produce more useful diffs.

```CSS
.selector {
  box-shadow:
    1px 1px 3px  #fff inset,
    3px 9px 12px #000;
}
```

## 5. Properties Order

1. Content property (if needed)
2. Positioning
3. Display & Box Model
4. Other

**Example:**

```CSS
.selector:before {
  /* Content Property */
  content: "";

  /* Positioning */
  position: absolute;
  z-index: 10;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;

  /* Display & Box Model */
  display: inline-block;
  overflow: hidden;
  box-sizing: border-box;
  width: 100px;
  height: 100px;
  padding: 10px;
  border: 10px solid #333;
  margin: 10px;

  /* Other */
  background: #000;
  color: #fff;
  font-size: 16px;
  text-align: right;
}
```

## 6. External CSS & Device-dependent Styles

1. Do not use **`import`** rule in CSS.
2. Do not use one CSS file for all media-queries.
3. Include only general styles in one file.

**Don't:**
```CSS
@import url("path/to/css.css");
```

**Don't**

```CSS
@media (max-width: 600){
  /* ... */
}

@media (max-width: 1024){
  /* ... */
}

@media (max-width: 1400){
  /* ... */
}
```

**Do:**

```HTML
<link href="index.css" rel="stylesheet">
<link href="mobile.css" rel="stylesheet" media="(max-width: 600px)">
<link href="desktop.css" rel="stylesheet" media="(max-width: 1024px)">
<link href="desktop-hd.css" rel="stylesheet" media="(max-width: 1400px)">
```

## 7. Irrational Selectors

Keep your code smart, avoid using unnecessary selectors.

**Bad:**

```CSS
.movie-card ul li a span {
 
}
```

**Better:**

```CSS
.movie-card span {

}
```

**Ideal:**
```CSS
.movie-card__likes {
  
}
```

## 8. Class Names

1. Keep classes lowercase and use dashes as a replacement for space (not underscores or camelCase). Dashes serve as natural breaks in related class (e.g., `.btn` and `.btn-danger`).
2. Use underscores in classnames to show modular inheritance.<br>
E.g., `div.movie-block>ul.movie-block__list>li.movie-block__item`
3. Avoid excessive and arbitrary shorthand notation. `.btn` stands for _button_, but `.s` doesn't mean anything.
4. Keep classes as short and succinct as possible.
5. Use meaningful names; use structural or purposeful names over presentational.

## 9. Vendor Prefixes

It is important to define your **Target Audience** (TA) and make a research.
If your TA uses old browsers or so-called browsers (like IE), then you will need to use vendor-prefixed properties, otherwise, avoid them.

## 10. Other

1. Write valid CSS where possible
2. We use [normalize.css](https://github.com/necolas/normalize.css/blob/master/normalize.css) for improved cross-browser rendering 
3. We reset box-sizing to border-box for every element in our CSS. This allows us to more easily assign widths to elements that also have padding and borders.

---------------------

### Sources

1. [Idiomatic CSS](https://github.com/necolas/idiomatic-css)
2. [ThinkUp](https://github.com/ThinkUpLLC/ThinkUp/wiki/Code-Style-Guide:-CSS)