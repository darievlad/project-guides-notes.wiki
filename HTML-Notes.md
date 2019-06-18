## Project Structure

```
static/
|
|– css/
|   |– core.css       # Main CSS file used for every page
|   ...               # Etc…
|
|– js/
|   |– core.js        # Main JavaScript File used for every page
|   ...               # Etc…
|
|– fonts/
|   |– Roboto.woff
|   |– Roboto.woff2
|   |– Roboto.ttf
|   |– Roboto.svg
|   ...          
|
|– img/
|   |– sprite.png     # Main sprite for website
|   ...               # Etc…
|
|– ...
|
uploads/
|
|- images/
|
|- videos/
|
|- ...
`– index.html         # Main HTML file
```

1. **`static`** folder is used for the content that user cannot change.
2. **`uploads`** folder is used for the content that can be uploaded by users. It's structure can be changed.
3. Root folder is used for HTML files.