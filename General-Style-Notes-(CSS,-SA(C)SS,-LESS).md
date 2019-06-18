## 1. Use *rem*

Use **rem** everywhere instead of **px**, because the rem value depends on the `font-size` property of the `:root` element, it is much easier to scale the website on different screens, only by replacing the `font-size` value in `:root` element (`html {}`).

**For example need to scale down by 5 pixels for tablets:**

```CSS
html {
  font-size: 16px; /* main_value */
}

.header {
  position: relative;
  width: 100vw;
  height: 100vh;
  min-height: 36rem;
  background: url("../img/header-bg.svg");
  background-size: cover;
}

.nav {
  height: 4.5rem;
  line-height: 2.5rem;
}
/* and etc... */

/* Scaling down for tablets */
@media (max-width: 1024) {
  html {
    font-size: 11px; /* main_value - 5px */
  }
}
```

## 2. Root *font-size* value dependent on the view width

This is necessary for the same website display on different screens.
By default we use a `font-size` value of `1.5625vw`, which equals `20px` for a view width of `1280px`.

**Example:**

```CSS
html {
  font-size: 1.5625vw;
}
```
**Why focusing for *1280px*?**

Design of website by default created for HD (`1280x720`) screen resolution, so the layout styles (`CSS/SA(C)SS/LESS`) is initially created for this screen and then will be scaled according to it.

**Why targeting on value *20px* but not *16px*?**

Indeed, in most cases the default value of root `font-size` in the browser is `16px`, but using this value is not very convenient (for calculation), since for `width`/`length`/`margins`, etc. also used **rem** units.

**For example we have block in design `.wrapper` with width `250px`:**
```CSS
/* If focus on the value of font-size 16px, then: */
.wrapper {
  width: 15.625rem; /* Divided 250 by 16, (250/16) */
}

/* If 20px, it is more convenient and less characters are spent: */
.wrapper {
  width: 12.5rem; /* Divided 250 by 20, (250/20) */
}
```

## 3. Mobile and bigger than HD+
For mobile and bigger than HD+ view width use static value for root `font-size`.

**For mobile:**
```CSS
@media (max-width: 768px) {
  html {
    font-size: 20px;
  }
}
```

**For HD+ and bigger:**
```CSS
@media (min-width: 1600px) {
  html {
     font-size: 25px;
  }
}
```
Also for HD+ and bigger view width need to use block **wrapper** for website content that has `max-width` and centered.

**Example:**
```CSS
.wrapper {
  max-width: 2000px; /* Or 2000/20 = 100rem */
  margin: 0 auto;
}
```