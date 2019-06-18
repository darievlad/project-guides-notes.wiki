## **1. General Rules**

### 1.1 Indentation
Use 2 spaces instead of TAB.
Don’t use tabs and mixed tabs or spaces for your markup.

**Don't:**
```HTML
<ul>
      <li>Hello</li>
      <li>World</li>
</ul>
```


**Do**:
```HTML
<ul>
  <li>Hello</li>
  <li>World</li>
</ul>
```




### 1.2 Capitalization

Use only lowercase letters. 
This applies to HTML element names, attributes, attribute’s values.

**Don't:**
```HTML
<IMG SRC="../IMG/2.jpg" ALT="SOME FALLBACK CONTENT">
```

**Do**
```HTML
<img src="../img/2.jpg" alt="Some Fallback Content">
```

### 1.3 Encoding
Use only UTF-8 (no BOM)
Make sure that your code editor uses UTF-8 without a byte order mark.

### 1.4 Comments
Use comments only to explain tricky parts of your code or mark todo’s.

**Don't:**
```HTML
<!-- BLOCK START -->
<div class="block">Some Block</div>
<!-- BLOCK END -->
```

**Do:**
```HTML
<!-- data-pz changes span inside h1, don't delete it! -->
<div class="container" data-pz="Je32sd">
  <h1>Your browser version is outdated.<span></span></h1>
</div>
```

### 1.5 Blank Lines

Do not add blank lines without a reason.
For readability, add blank lines to separate large or logical code blocks. 


**Don't:**

```HTML
<!DOCTYPE html>

<html lang="en">

<head>
  
  <meta charset="UTF-8">
  <title>Document</title>
  
</head>

<body>
  
</body>

</html>
```

**Do:**

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
</head>
<body>
  <div class="movie-card">
    <h1>Movie Title</h1>
      <ul class="movie-card__rating">
        <li>1</li>
        <li>2</li>
        <li>3</li>
        <li>4</li>
        <li>5</li>
      </ul>
      <span class="movie-card__time">h ago</span>
  </div>
  
  <div class="movie-card">
    <h1>Movie Title</h1>
      <ul class="movie-card__rating">
        <li>1</li>
        <li>2</li>
        <li>3</li>
        <li>4</li>
        <li>5</li>
      </ul>
      <span class="movie-card__time">h ago</span>
  </div>
  
  <div class="movie-card">
    <h1>Movie Title</h1>
      <ul class="movie-card__rating">
        <li>1</li>
        <li>2</li>
        <li>3</li>
        <li>4</li>
        <li>5</li>
      </ul>
      <span class="movie-card__time">h ago</span>
  </div>
</body>
</html>
```

## **2. Coding Style  **

### 2.1 Doctype
 Always declare the document type as the first line in your document like this:
```HTML
<!DOCTYPE html>
```

Write `doctype` in uppercase letters and `html` in lowercase letters.

###   2.2 Language Declaration
 It is recommended to declare document’s language:  

```HTML
<html lang="en">
```

Declaring language is important for accessibility applications and search engines.

###   2.3 IE Compatiblity Mode 
Internet Explorer supports the use of a document compatibility `<meta>` tag to specify which version of IE the page should be rendered as. Unless circumstances require otherwise, it's most useful to instruct IE to use the latest supported mode with edge mode.  You need to specify this `<meta>` as the **first** tag in `<head>`

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
  <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
  <!-- The rest of the code -->
```

###   2.4 CSS and JavaScript Includes
 You can omit type attribute if you are using `text/css` for css and `text/javascript` for javascript.

### 2.5 Omitting tags 
Although, HTML5 spec allows you to omit some tags it is not recommended to.
Also, don’t omit `<html>`, `<head>` and `<body>`.

###  2.6 Quotes
 HTML5 allows to omit quotation marks but it is highly not recommended.
 Always use double quotation marks when quoting attributes values.  

### 2.7 Attributes order 
HTML attributes should come in this particular order for easier reading of code.

1.   `class`
2. `id`, `name`
3. `data-*`, `rel`
4. `src`, `for`, `type`, `href`, `value`
5. `title`, `alt`
6. `aria-*`, `role`
7. Other attributes in any order

###   2.8 Image Attributes
Always use `alt` attribute in order to provide fallback content. 
Define image size, where possible. It reduces flickering because the browser can reserve space for images before they are loaded.

### 2.9 Reducing markup 
Always refactor your code and remove redundant markup.  

### 2.10 Class Names
1. Keep classes lowercase and use dashes as a replacement for space (not underscores or camelCase). Dashes serve as natural breaks in related class (e.g., `.btn` and `.btn-danger`).
2. Use [BEM](https://en.bem.info/methodology/).
3. Avoid excessive and arbitrary shorthand notation. `.btn` stands for _button_, but `.s` doesn't mean anything.
4. Keep classes as short and succinct as possible.
5. Use meaningful names; use structural or purposeful names over presentational.
6. Use .js-* classes to denote behavior (as opposed to style), but keep these classes out of your CSS.
7. By naming classes like `icon1`, `icon2`, `icon3`, etc. you will be executed immediately.